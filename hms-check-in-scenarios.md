# Single and group check-in scenarios

Server verification used property `ABCH1` and branch `BR001` on December 1, 2026. Use the bearer token returned by `POST /api/UserAccessMaster/BtnSubmitLogin`. Both workflows use `POST /api/CheckIn/CreateCheckInDetail` with `Content-Type: application/json`.

## Single check-in request

This uses the server’s Classic Queen sample room. The date and time fields are hotel-local. Before using this request on a later date, update the dates and times to match the stay. For a real stay, use the actual guest and agreed tariff. The example uses a labelled test guest and the sample room’s configured tariff of zero.

```json
{
  "propertyCode": "ABCH1",
  "branchCode": "BR001",
  "checkInType": "WalkIn",
  "checkInDate": "2026-12-01",
  "checkInTime": "14:00:00",
  "checkOutDate": "2026-12-02",
  "checkOutTime": "11:00:00",
  "noofDays": 1,
  "guestDetails": [
    { "guestName": "QA Check-in Guest", "guestNation": "INDIA", "isPrimaryGuest": true }
  ],
  "bookingDetail": [
    {
      "roomNo": "HMS-SAMPLE-RM-01",
      "roomCode": "HMS-SAMPLE-RT-01",
      "roomType": "Classic Queen",
      "noofRoom": 1,
      "noofAdult": 1,
      "planCode": "EP",
      "traiff": 0
    }
  ]
}
```

## Group check-in request

Post the group in one request with one row per physical room. The selected room types and room numbers must match the server configuration. Apply the same date, guest, and tariff rules as the individual request.

```json
{
  "propertyCode": "ABCH1",
  "branchCode": "BR001",
  "checkInType": "Group",
  "checkInDate": "2026-12-01",
  "checkInTime": "14:00:00",
  "checkOutDate": "2026-12-02",
  "checkOutTime": "11:00:00",
  "noofDays": 1,
  "guestDetails": [
    { "guestName": "QA Group Lead", "guestNation": "INDIA", "isPrimaryGuest": true },
    { "guestName": "QA Group Companion", "guestNation": "INDIA", "isPrimaryGuest": false }
  ],
  "bookingDetail": [
    {
      "roomNo": "HMS-SAMPLE-RM-01",
      "roomCode": "HMS-SAMPLE-RT-01",
      "roomType": "Classic Queen",
      "noofRoom": 1,
      "noofAdult": 1,
      "planCode": "EP",
      "traiff": 0
    },
    {
      "roomNo": "HMS-SAMPLE-RM-02",
      "roomCode": "HMS-SAMPLE-RT-02",
      "roomType": "Superior Twin",
      "noofRoom": 1,
      "noofAdult": 1,
      "planCode": "EP",
      "traiff": 0
    }
  ]
}
```

## Creation and read-back

| Scenario | Request values or setup | Expected result | BR001 result |
| --- | --- | --- | --- |
| Single walk-in | Use the single request with an active primary room in a room type with available capacity. | HTTP 201 and one active room. | HTTP 201, followed by HTTP 200 with one room. |
| Same-day stay | On the single request, set `checkOutDate` equal to `checkInDate`, `checkOutTime` to `17:00:00`, and `noofDays` to `0`. | HTTP 201 and the same arrival and departure dates on read-back. | HTTP 201, followed by HTTP 200 with matching dates. |
| Overseas guest with Form C | Use an eligible room and the guest’s actual country. Include `formCDetails` with `passportDetails` when required by the hotel workflow. `arrivalDetails.hotelArrivalTime` can be omitted when unavailable. | HTTP 201, Form C linked to the stay, and room status `F`. | Previously passed on isolated SQL Server. A live overseas guest and Form C were outside this run. |
| Group walk-in | Use the group request with two distinct eligible rooms. | HTTP 201 and both rooms under one check-in number. | HTTP 201 and HTTP 200 on read-back. Both rooms shared the saved group code and the same primary guest code. |
| Group with advance | On the group request, add `paymentDetail` with a configured `mainModeId`, `mainModeType`, and the actual `amountPaid`. Run only when a payment should be recorded. | HTTP 201 and one advance receipt for the group. | Previously passed on isolated SQL Server. The live run used no advance. |
| Single or group reservation conversion | Set `checkInType` to `Reservation`, pass the actual `reservationNo`, and supply one row per assigned room. Match the reserved count for each selected room type. For a mixed-type reservation, each room type can be converted separately. | HTTP 201, selected holds converted, and holds for any other room types preserved. | Full two-room group conversion returned HTTP 201. Read-back returned HTTP 200 and confirmed both holds converted. Partial conversion and single reservation conversion were outside this run. |
| Incorrect reservation room count | Reserve two rooms of the same type, then send a conversion with one room of that type. | HTTP 400 and both reservation holds retained. | Requires a matching reservation and eligible room. |
| Repeated reservation conversion | After converting a room type, send another conversion for that same type and reservation under a different check-in number. | HTTP 400 and no additional room assignment. | Requires a successful conversion first. |
| Duplicate check-in number | Repeat a successful create with the same explicit `checkInNo`. | HTTP 400 and the original room assignments retained. | Both the single and group retries returned HTTP 400. |
| Occupied or dirty second room | Use an eligible first room. Use an occupied or dirty room as the second `bookingDetail` row. | HTTP 400 and the first room remains vacant. | Both cases returned HTTP 400. Room reads returned HTTP 200 and confirmed rollback. |
| Competing groups | Send two requests with distinct check-in numbers. For the reservation race, both requests use the same reservation and rooms. | One HTTP 201 and one HTTP 400. | Live conversion requests returned HTTP 400 and 201. The rejected check-in number returned HTTP 404. |
| Stay list and details | Read `GET /api/CheckIn/GetActiveCheckInList?propertyCode=ABCH1` and `GET /api/CheckIn/GetCheckInDetails?propertyCode=ABCH1&checkInNo=<saved number>`. Resolve the check-in number using the assigned room in the active list when it was generated by the server. | HTTP 200 and one row per occupied room. The creation response’s `data` contains the legacy result string. | The active list, both saved detail calls, and the in-house report returned HTTP 200 and agreed on all three room assignments. |

## Verified negative cases

| Scenario | Inputs | Observed server response |
| --- | --- | --- |
| Missing authentication | Send either creation request without a bearer token. Also call the active list and details without a token. | HTTP 401. |
| Wrong branch | Send `branchCode: "BR002"` with the BR001 token. | HTTP 403. |
| Wrong property | Send `propertyCode: "QZ999"` for creation, active list, or details with the BR001 / ABCH1 token. | HTTP 403. |
| Invalid dates | Use `checkInDate: "0001-01-01"` or make `checkOutDate` earlier than `checkInDate`. | HTTP 400. |
| Invalid times | Use `checkInTime: "1.01:00:00"` or set arrival and departure to the same date with departure at `11:00:00` and arrival at `14:00:00`. | HTTP 400. |
| Missing room data | Send `bookingDetail: []`, a room with `roomCode: ""`, or a group room list with a `null` element. | HTTP 400. |
| Missing guest data | Send `guestDetails: []`, `guestDetails: [null]`, or a group’s marked primary guest with `guestName: ""`. | HTTP 400. |
| Duplicate physical room | In one group, use room numbers `HMS-SAMPLE-RM-01` and ` hms-sample-rm-01 `. | HTTP 400. |
| Mismatched room and type | Use `HMS-SAMPLE-RM-01` with `roomCode: "HMS-SAMPLE-RT-02"`. | HTTP 400. |
| Secondary-priority room | Use room `101` and type `CLUB`. | HTTP 400. |
| Inactive room type | Send the single request with `HMS-SAMPLE-RM-01`, whose room type is inactive. | HTTP 400. The room remained vacant. |
| Inactive second group room | Send the group request with `HMS-SAMPLE-RM-02` second. | HTTP 400. The first room remained vacant and the rejected stay returned HTTP 404. |
| Unknown reservation | Use `checkInType: "Reservation"`, the first sample room, and an unused reservation number. | HTTP 400. The room remained vacant. |

The initial server run checked 20 rejected create requests before the approved sample inventory was activated. The active list and room master reads afterward confirmed that the rejected stays did not appear and the tested rooms retained their original assignments. In that run, room `101` had secondary priority, sample room `01` had an inactive type, and sample room `02` and its type were inactive.

## Persisted server records

The approved sample room type and room updates returned HTTP 200. The records below are labelled QA samples. The initial single stay and reservation-based group stay were both active after the API process restarted. The group stay was later checked out to make the rooms available for the direct group test.

| Saved record | Server reference | Rooms | Create | Read-back |
| --- | --- | --- | --- | --- |
| Same-day single walk-in | `QA-CI-1201112511-S` | `HMS-SAMPLE-RM-01` | HTTP 201 | HTTP 200 |
| Group reservation | `QA-R-1201112511` | Superior Twin and Deluxe King | HTTP 201 | HTTP 200 before and after conversion |
| Group check-in from the reservation | `QA-CI-1201112511-R` | `HMS-SAMPLE-RM-02`, `HMS-SAMPLE-RM-03` | HTTP 201 | HTTP 200 |
| Rejected concurrent conversion | `QA-CI-1201112511-G` | Same two rooms | HTTP 400 | HTTP 404 |

The saved single request used `checkInDate` and `checkOutDate` of `2026-12-01`, with arrival at `14:00:00` and departure at `17:00:00`. The saved group request used `checkInType: "Reservation"`, the group reservation number, the two group rooms above, and departure on `2026-12-02` at `11:00:00`. The primary guest was second in `guestDetails`. Both saved rooms point to that guest’s code and share the same group code.

## Direct group walk-in after room release

Applied checkout upgrade 011 to `HMS_Web_Site`. The original group’s test arrival time of `14:00:00` was later than the hotel clock. For that QA stay, the two stay detail rows and registration were corrected to its recorded creation time of `11:25:19` so the normal checkout workflow could run.

| Action | Observed response | Server evidence |
| --- | --- | --- |
| Preview checkout for `QA-CI-1201112511-R` | HTTP 200 | Amount due was zero. |
| Post the original group’s checkout and read the saved checkout | HTTP 201 and 200 | Checkout ID `1`, zero received, two rooms released to dirty. |
| Read the original active stay | HTTP 404 | The group no longer occupied either room. |
| Mark each room clean and confirm vacancy | HTTP 200 for each action and the read | `HMS-SAMPLE-RM-02` and `HMS-SAMPLE-RM-03` were vacant before check-in. |
| Create direct group walk-in with `checkInType: "Group"` | HTTP 201 | Saved `QA-GW-1201-R0203`. |
| Read the new active group | HTTP 200 | Both rooms were occupied under `QA-GW-1201-R0203` with group code `QAGPQA-GW-1201-R0203`. |
| Reuse the same check-in number | HTTP 400 | The saved group retained both rooms. |

At the end of that run, the database showed two released inventory holds for the original group and two active holds for the direct walk-in. The direct walk-in was later checked out to test separate check-ins for one party.

## Separate check-ins for one party

The direct walk-in `QA-GW-1201-R0203` was checked out at zero balance as checkout ID `2`. Both rooms were marked clean before the next test. The two requests used `checkInType: "Group"`, distinct check-in numbers, one guest and one room each, and the shared `groupCode` `QA-PARTY-1201-0203`.

| Test | Observed response | Server evidence |
| --- | --- | --- |
| Send both complete stay documents as an array in a single create request | HTTP 400 | Both detail requests returned HTTP 404 and both rooms stayed vacant. |
| Submit both complete stay documents as separate concurrent requests | HTTP 201 for each | `QA-GC-1201-02` and `QA-GC-1201-03` were saved. |
| Read each saved stay | HTTP 200 for each | The stays had different guest codes and separate room assignments. |
| Read room assignments | HTTP 200 | Rooms `HMS-SAMPLE-RM-02` and `HMS-SAMPLE-RM-03` were occupied under the two distinct check-in numbers and the shared group code. |

The separate-request workflow remains available. The dedicated [group check-in route](hms-api-reference.md#multiple-separate-stays-in-one-group-request) now posts multiple separate stays in one transaction.

## Transactional group check-in on BR001

The two older QA stays were checked out at zero balance so the same approved sample rooms could be reused. The batch used one unique request ID and two new walk-in stay documents. It saved the following separate check-ins under group code `GPc8f638acba62409698f6eaef1e731e9e`.

| Check-in | GRC | Room |
| --- | --- | --- |
| `2026CN000001` | `2026GRC000006` | `HMS-SAMPLE-RM-02` |
| `2026CN000002` | `2026GRC000007` | `HMS-SAMPLE-RM-03` |

| Scenario | Observed results |
| --- | --- |
| Unauthenticated, wrong branch, or unrelated property | HTTP 401, 403, and 403. |
| Missing UUID, fewer than two stays, null stay, nested branch mismatch, duplicate room, existing stay, or reservation mode | HTTP 400. |
| Second stay assigned a dirty room | HTTP 400. The first stay’s room was still vacant on HTTP 200 read-back. |
| Clean the second room and submit the same batch twice concurrently | HTTP 201 and 200 with matching response data. |
| Read back each stay and both room assignments | HTTP 200. SQL confirmed one saved batch and exactly two guest, stay, and registration records. |
| Replay the exact saved batch or change a guest name under the same UUID | HTTP 200 and 409. |
