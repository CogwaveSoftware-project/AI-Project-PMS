# CogHMS frontend API reference

This reference covers routes exposed by the local FrontOfficeApplication build. The accompanying [OpenAPI snapshot](hms-openapi.json) includes exact request schemas, nested fields, parameter types, and content types. A running instance also serves Swagger UI at `/swagger/index.html` and OpenAPI JSON at `/swagger/v1/swagger.json`.

## Authentication and tenant selection

1. Use `GET /api/UserAccessMaster/GetBranchesByMasterUser` to retrieve branches for the supplied credentials. Use HTTPS and keep the credential-bearing URL out of client logs and analytics.
2. Send the credentials and selected branch to `POST /api/UserAccessMaster/BtnSubmitLogin` using `LoginBranchRequest`. Read the JWT from `data.jwtToken`. Check `data.serialKeyExpired` and require a token before entering the authenticated UI. The API can return a success envelope without a token when the property lacks a licence.
3. Send `Authorization: Bearer <token>` on protected calls. The backend selects the tenant database from the token's `Branch_code` claim. Supply the matching branch and property where the endpoint declares those inputs. Preserve each endpoint's parameter location and naming from OpenAPI.
4. Treat HTTP 401 as an authentication failure. On HTTP 400, check for the response envelope, ASP.NET validation errors, or a plain error string.

## Response handling

Many controller actions return a JSON envelope shaped like `{"success":true,"message":"Success","data":{}}`. The shape of `data` varies by action. The current Swagger output describes requests more fully than responses because many controller actions return `IActionResult`. Confirm untyped response payloads against a test instance before binding UI fields. Use the action-specific content type for file operations.

### Error logs and trace IDs

API responses include the `X-Trace-Id` header. An unexpected HTTP 500 also includes the ID as the JSON field `traceId` alongside a generic error message. Display the trace ID when asking a user to report an error. The header is available to cross-origin frontend callers.

Find the API logs in `logs/hms-errors-*.jsonl` beside the deployed application. Set `ErrorLogging__Directory` on IIS to choose a different directory. Grant the app pool identity Modify access to that directory and keep it outside the public web root. Logs roll daily or at 10 MiB and retain up to 14 files. If the directory is unavailable at startup, the application writes safe error events to standard error.

Search the log for `TraceId`. Entries include the route template, HTTP status, exception types, stack frame method names, and SQL error numbers where available. The logger records managed startup failures, unexpected request failures, HTTP 5xx responses, and caught exceptions in the Master, User Access, File Storage, GST, and Tax Calculation handlers. Request bodies, query strings, authorization values, and exception messages are omitted from these logs.

### Input validation and property access

- Use the endpoint's required fields and limits from OpenAPI. HTTP 400 can include an `errors` map from model validation, an API `message`, or a plain message from a legacy action.
- Property-scoped Master, User Access, Reservation, Billing, Advances, Tax Calculation, File Storage, GST, and operational query actions require active membership in the requested property and JWT branch. HTTP 403 indicates missing membership or a mismatched branch. Specific operations can also require an operation-right grant.
- Send one property and its authenticated branch per Master write. Room and company tariff lists must contain objects for the same property. Master writes use the authenticated user for auditing. Supply positive saved IDs for deletes, and provide saved room identity and previous room, type, and floor codes for room updates.
- `GetNextMasterCode` accepts a supported master table and its code column, such as `Tbl_Guest_Master` and `GuestCode`. The prefix is matched literally.
- Use ordered dates and times for same-day reservations and stays. A check-in booking row represents one physical room. Guest counts and rates must be nonnegative. A positive embedded advance requires a payment mode ID and name. Paid and balance amounts use at most two decimals.
- Send a calculation date, nonnegative tariff and extra charges, and a matching property and branch to `CalculateDynamicTaxes`. A percentage discount accepts values from 0 to 100.
- File lookup and deletion require a non-empty UUID. A valid UUID for an absent file returns HTTP 404. Upload uses a multipart form with an attachment, reference code, reference type, table code, property, and branch. A GSTIN uses 15 alphanumeric characters. State lookups use a two-letter country code.
- `SaveProductLicenceKey` requires the branch, numeric product key, serial key, and an ordered licence period. A serial key may contain hyphens.

## Front-desk calls

- Search for a guest with `GetGuestSearchList`, then check room inventory with `GetRoomAvailability` or `GetChartAvailability`. Use the reservation lookup and pricing endpoints to populate booking forms.
- Create a reservation with `CreateReservationDetail`. You can omit `paymentDetail` when no advance is collected. Retrieve its details with `GetReservationCompleteDetails`. Cancel using `BookingCancellationDetail`.
- Submit check-in with `CreateCheckInDetail`. Include a named guest, valid stay dates, and a distinct `roomNo` and matching `roomCode` on each booking row. Send dates as ISO date/time values and optional time-of-day fields as .NET time strings such as `14:00:00`. For a reservation conversion, send `checkInType: "Reservation"` and the reservation number. Success returns HTTP 201 with a string in `data`. HTTP 400 can contain a plain error string. HTTP 403 covers a mismatched branch or a user without active membership in the requested property and branch. The JWT supplies the recorded user code.
- Fetch occupied rooms with `GetActiveCheckInList?propertyCode=...`. The branch comes from the JWT. HTTP 200 returns an envelope with one row per occupied room in `data`, including `checkInNo`, `roomNo`, `guestCode`, `arrivalDate`, and `departureDate`. An empty result returns `data: []`.
- Fetch a single active stay with `GetCheckInDetails?propertyCode=...&checkInNo=...`. It returns the same room-row format for that check-in, including multiple rows for a group stay. HTTP 404 indicates there are no active rooms for that check-in in the requested property and authenticated branch.
- For a reservation conversion, send one booking row per selected room. For each room type selected, the room count must match its unconverted reservation inventory. The reservation header gets the check-in number when all its inventory has been converted.
- The backend can generate a guest code for a new guest, and the current financial-year configuration supplies omitted check-in and GRC numbers. Positive advances submitted with check-in appear as credits on that stay's folio. For card advances, the stored reference uses the last four characters.
- For check-in, send `bookingDetail` as an array of objects. For reservations, send one booking object or an array of booking objects. Both workflows store a JSON array in `BookingDetailsJson`. Check-in details reads use the saved room rows.
- The check-in endpoints require the tenant schema from [001-HMS-CheckIn.sql](../DataBase/001-HMS-CheckIn.sql), applied after the HMS baseline.

## Route catalog

The tables list the existing controller actions by module. For each named request model, use the matching definition under `components.schemas` in the OpenAPI snapshot. The snapshot contains the development WeatherForecast route as well.

### UserAccessMaster

Login, property and branch selection, user administration, menus, and permissions.

`BtnSubmitLogin` takes a JSON object with `username`, `password`, `branchCode`, and a numeric `roleId`. Include `propertyCode` when the user has selected a property. When supplied, it must match the user's property. An invalid credential or property combination returns HTTP 401.

The three bulk permission and rights operations take a top-level JSON array of the specified model. `ChangeUserPassword` currently takes its three inputs in the query string. Use HTTPS and keep credential-bearing URLs out of logs.

User creation returns HTTP 201. User updates, deletion, and password changes return HTTP 200 on success. Permission and rights saves return HTTP 201 for both inserts and updates. Read back submenu permissions through `data.menus[].subMenus`, access rights through `data.accessRights`, and operation rights through `data.operationRights`. The general submenu list groups `subMenus` by `mainMenuId`.

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `GET` | `/api/UserAccessMaster/GetBranchesByMasterUser` | Username (query), Password (query) |
| `POST` | `/api/UserAccessMaster/BtnSubmitLogin` | LoginBranchRequest |
| `GET` | `/api/UserAccessMaster/GetUserMasterList` | PropertyCode (query) |
| `POST` | `/api/UserAccessMaster/CreateUserMaster` | UserMaster |
| `PUT` | `/api/UserAccessMaster/UpdateUserMaster` | UserMaster |
| `DELETE` | `/api/UserAccessMaster/DeleteUserMaster` | UserCode (query), PropertyCode (query) |
| `PUT` | `/api/UserAccessMaster/ChangeUserPassword` | UserCode (query), PropertyCode (query), NewUserPassword (query) |
| `GET` | `/api/UserAccessMaster/GetBranchesList` | None |
| `GET` | `/api/UserAccessMaster/GetPropertiesList` | None |
| `GET` | `/api/UserAccessMaster/GetRoleMasterList` | None |
| `GET` | `/api/UserAccessMaster/GetMainMenuList` | None |
| `GET` | `/api/UserAccessMaster/GetSubMenuList` | None |
| `POST` | `/api/UserAccessMaster/SaveMenuWithSubMenu` | MenuWithSubMenuModel |
| `DELETE` | `/api/UserAccessMaster/DeleteMainMenuDetail` | MainMenuId (query) |
| `DELETE` | `/api/UserAccessMaster/DeleteSubMenuDetail` | SubMenuId (query) |
| `GET` | `/api/UserAccessMaster/GetUserPermissionAccessList` | PropertyCode (query), UserCode (query), RoleId (query) |
| `POST` | `/api/UserAccessMaster/InsertUserPermissionAccessMaster` | UserPermissionAccessMaster[] |
| `GET` | `/api/UserAccessMaster/GetAccessRightsList` | None |
| `GET` | `/api/UserAccessMaster/GetOperationRightsList` | None |
| `POST` | `/api/UserAccessMaster/SaveAccessOROperationRights` | RightsMasterRequest |
| `DELETE` | `/api/UserAccessMaster/DeleteAccessRightsDetail` | AccessRightId (query) |
| `DELETE` | `/api/UserAccessMaster/DeleteOperationRightsDetail` | OperationRightId (query) |
| `GET` | `/api/UserAccessMaster/GetUserAccessRightsList` | PropertyCode (query), UserCode (query), RoleId (query) |
| `POST` | `/api/UserAccessMaster/InsertUserAccessRightsMaster` | UserAccessRightsMaster[] |
| `GET` | `/api/UserAccessMaster/GetUserOperationRightsList` | PropertyCode (query), UserCode (query), RoleId (query) |
| `POST` | `/api/UserAccessMaster/InsertUserOperationRightsMaster` | UserOperationRightsMaster[] |

### Master

Hotel reference data and master record maintenance, including rooms, tariffs, companies, financial years, and taxes.

The room detail and company tariff create and update routes take top-level JSON arrays. Use one request object per room or company tariff row. Other Master writes use the request shape listed below.

Send each `paxRates` value in room-type and company-tariff requests as a nested array of `PlanRateDto` objects. The backend serializes the list for the database and returns it as an array when reading the master record.

For a room-detail update, send `roomDetailId` and the existing `oldRoomNo`, `oldRoomCode`, and `oldFloorCode` along with the requested values. The submode list groups its `subModes` by `mainModeId`.

#### Master field validation

| Master | Required fields and rules |
| --- | --- |
| Named masters | Send the business code and name on creation. ID-based updates require the positive saved ID and the name being saved. Floor and room-type updates use their existing codes. |
| Rooms and company tariffs | Use a saved floor and room type for a room, or a saved company and room type for a company tariff. Rates and guest counts must be nonnegative. Within a rate plan, use distinct positive `paxNo` values. Duplicate room or tariff rows are rejected. All rows in one room or tariff request commit together. |
| Occupied rooms | Use the stay operations to change an active assignment. Room Master rejects updates that would remove or move the assigned stay. |
| Tax descriptions | Send a percentage from 0 to 100, ordered dates, and nonnegative amount limits. `toAmount: 0` leaves the upper amount open. |
| Payment modes | Send a name to create a main mode. Omit the submode to create only the main record. To add a submode to an existing mode, set `isExistingMainMode: true` and send `mainModeId` and `subModeType`. The ID must belong to the same property and branch. Duplicate main names and duplicate submode names within a main mode are rejected. |
| Form C and financial periods | Standalone Form C requires a guest code, passport and visa numbers, ordered issue and expiry dates, and an arrival date. Send a Form C code on creation and an existing ID on update. Financial Master writes require ordered period dates and a positive financial code. Activating a second period for the same property and branch returns HTTP 400. |

Invalid input returns HTTP 400. The model-validation `errors` map identifies individual fields. A business-rule response can contain a `message` or a plain string. See each request schema in [OpenAPI](hms-openapi.json) for field lengths and numeric limits.

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `GET` | `/api/Master/GetFloorMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateFloorMasterDetail` | FloorMasterRequestModel |
| `PUT` | `/api/Master/UpdateFloorMasterDetail` | FloorMasterRequestModel |
| `DELETE` | `/api/Master/DeleteFloorMasterDetail` | FloorId (query), FloorCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetFinancialMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/SaveorUpdateFinancialMasterDetail` | FinancialMasterModel |
| `DELETE` | `/api/Master/DeleteFinancialMasterDetail` | FinId (query), PropertyCode (query) |
| `GET` | `/api/Master/GetRoomTypeMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateRoomTypeMasterDetail` | RoomTypeMasterRequestModel |
| `PUT` | `/api/Master/UpdateRoomTypeMasterDetail` | RoomTypeMasterRequestModel |
| `DELETE` | `/api/Master/DeleteRoomTypeMasterDetail` | RoomId (query), RoomCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetPlanMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreatePlanMasterDetail` | PlanMasterModel |
| `PUT` | `/api/Master/UpdatePlanMasterDetail` | PlanMasterModel |
| `DELETE` | `/api/Master/DeletePlanMasterDetail` | PlanId (query), PlanCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetRoomDetailMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateRoomDetailMasterDetail` | RoomDetailMasterRequestModel[] |
| `PUT` | `/api/Master/UpdateRoomDetailMasterDetail` | RoomDetailMasterRequestModel[] |
| `DELETE` | `/api/Master/DeleteRoomDetailMasterDetail` | RoomDetailId (query), RoomNo (query), RoomCode (query), FloorCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetPurposeMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreatePurposeMasterDetail` | PurposeMasterModel |
| `PUT` | `/api/Master/UpdatePurposeMasterDetail` | PurposeMasterModel |
| `DELETE` | `/api/Master/DeletePurposeMasterDetail` | PurposeId (query), PurposeCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetPaymentMainMasterList` | PropertyCode (query) |
| `GET` | `/api/Master/GetPaymentSubMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/SaveMainandSubPaymentMode` | PaymentModeRequestModel |
| `DELETE` | `/api/Master/DeleteMainPaymentModeDetail` | MainModeId (query), PropertyCode (query) |
| `DELETE` | `/api/Master/DeleteSubPaymentModeDetail` | SubModeId (query), PropertyCode (query) |
| `GET` | `/api/Master/GetIdentityproofMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateIdentityproofMasterDetail` | IdentityproofMasterModel |
| `PUT` | `/api/Master/UpdateIdentityproofMasterDetail` | IdentityproofMasterModel |
| `DELETE` | `/api/Master/DeleteIdentityproofMasterDetail` | IdentityproofId (query), IdentityproofCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetTaxMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateTaxMasterDetail` | TaxMasterModel |
| `PUT` | `/api/Master/UpdateTaxMasterDetail` | TaxMasterModel |
| `DELETE` | `/api/Master/DeleteTaxMasterDetail` | TaxId (query), TaxCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetTaxDescriptionMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateTaxDescriptionMasterDetail` | TaxDescriptionMasterModel |
| `PUT` | `/api/Master/UpdateTaxDescriptionMasterDetail` | TaxDescriptionMasterModel |
| `DELETE` | `/api/Master/DeleteTaxDescriptionMasterDetail` | TaxDescriptionId (query), TaxDescriptionCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetCompanyMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateCompanyMasterDetail` | CompanyMasterModel |
| `PUT` | `/api/Master/UpdateCompanyMasterDetail` | CompanyMasterModel |
| `DELETE` | `/api/Master/DeleteCompanyMasterDetail` | CompanyId (query), CompanyCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetCompanyTraiffMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateCompanyTraiffMasterDetail` | CompanyTraiffRequestModel[] |
| `PUT` | `/api/Master/UpdateCompanyTraiffMasterDetail` | CompanyTraiffRequestModel[] |
| `DELETE` | `/api/Master/DeleteCompanyTraiffMasterDetail` | CompanyTraiffId (query), RoomCode (query), CompanyCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetRevenueMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateRevenueMasterDetail` | RevenueMasterModel |
| `PUT` | `/api/Master/UpdateRevenueMasterDetail` | RevenueMasterModel |
| `DELETE` | `/api/Master/DeleteRevenueMasterDetail` | RevenueId (query), RevenueCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetStewardMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateStewardMasterDetail` | StewardMasterModel |
| `PUT` | `/api/Master/UpdateStewardMasterDetail` | StewardMasterModel |
| `DELETE` | `/api/Master/DeleteStewardMasterDetail` | StewardId (query), StewardCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetItemMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateItemMasterDetail` | ItemMasterModel |
| `PUT` | `/api/Master/UpdateItemMasterDetail` | ItemMasterModel |
| `DELETE` | `/api/Master/DeleteItemMasterDetail` | ItemId (query), ItemCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetSegmentMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateSegmentMasterDetail` | SegmentMasterModel |
| `PUT` | `/api/Master/UpdateSegmentMasterDetail` | SegmentMasterModel |
| `DELETE` | `/api/Master/DeleteSegmentMasterDetail` | SegmentId (query), SegmentCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetSubSegmentMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateSubSegmentMasterDetail` | SubSegmentMasterModel |
| `PUT` | `/api/Master/UpdateSubSegmentMasterDetail` | SubSegmentMasterModel |
| `DELETE` | `/api/Master/DeleteSubSegmentMasterDetail` | SubSegmentId (query), SubSegmentCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetGuestMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateGuestMasterDetail` | GuestMasterModel |
| `PUT` | `/api/Master/UpdateGuestMasterDetail` | GuestMasterModel |
| `DELETE` | `/api/Master/DeleteGuestMasterDetail` | GuestId (query), GuestCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetFormCMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateFormCMasterDetail` | FormCRequestModel |
| `PUT` | `/api/Master/UpdateFormCMasterDetail` | FormCRequestModel |
| `DELETE` | `/api/Master/DeleteFormCMasterDetail` | FormCId (query), GuestCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetLedgerMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateLedgerMasterDetail` | LedgerMasterModel |
| `PUT` | `/api/Master/UpdateLedgerMasterDetail` | LedgerMasterModel |
| `DELETE` | `/api/Master/DeleteLedgerMasterDetail` | LedgerId (query), LedgerCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetTaxRulesMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateTaxRulesMasterDetail` | TaxRulesMasterModel |
| `PUT` | `/api/Master/UpdateTaxRulesMasterDetail` | TaxRulesMasterModel |
| `DELETE` | `/api/Master/DeleteTaxRulesMasterDetail` | TaxRulesId (query), TaxRulesCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetDriverMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateDriverMasterDetail` | DriverMasterModel |
| `PUT` | `/api/Master/UpdateDriverMasterDetail` | DriverMasterModel |
| `DELETE` | `/api/Master/DeleteDriverMasterDetail` | DriverId (query), DriverCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetBookingSourceMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateBookingSourceMasterDetail` | BookingSourceMasterModel |
| `PUT` | `/api/Master/UpdateBookingSourceMasterDetail` | BookingSourceMasterModel |
| `DELETE` | `/api/Master/DeleteBookingSourceMasterDetail` | BookingSourceId (query), BookingSourceCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetInstructionDepartmentMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateInstructionDepartmentMasterDetail` | InstructionDepartmentMasterModel |
| `PUT` | `/api/Master/UpdateInstructionDepartmentMasterDetail` | InstructionDepartmentMasterModel |
| `DELETE` | `/api/Master/DeleteInstructionDepartmentMasterDetail` | InstructionDepartmentId (query), InstructionDepartmentCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetSalesExecutiveMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateSalesExecutiveMasterDetail` | SalesExecutiveMasterModel |
| `PUT` | `/api/Master/UpdateSalesExecutiveMasterDetail` | SalesExecutiveMasterModel |
| `DELETE` | `/api/Master/DeleteSalesExecutiveMasterDetail` | SalesExecutiveId (query), SalesExecutiveCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetReservationPayModeMasterList` | PropertyCode (query) |
| `POST` | `/api/Master/CreateReservationPayModeMasterDetail` | ReservationPayModeMasterModel |
| `PUT` | `/api/Master/UpdateReservationPayModeMasterDetail` | ReservationPayModeMasterModel |
| `DELETE` | `/api/Master/DeleteReservationPayModeMasterDetail` | ReservationPayModeId (query), ReservationPayModeCode (query), PropertyCode (query) |
| `GET` | `/api/Master/GetNextMasterCode` | TableName (query), CodeColumn (query), Prefix (query), PropertyCode (query) |

### Reservation

Guest search, availability, booking details, pricing lookups, reservation creation, and cancellation.

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `GET` | `/api/Reservation/GetChartAvailability` | NoDays (query), checkInDate (query), PropertyCode (query) |
| `GET` | `/api/Reservation/GetRoomAvailability` | noDays (query), checkInDate (query), PropertyCode (query) |
| `GET` | `/api/Reservation/GetTaxDetails` | PropertyCode (query) |
| `GET` | `/api/Reservation/GetTaxRulesDetails` | PropertyCode (query) |
| `GET` | `/api/Reservation/GetPlanDetails` | PropertyCode (query) |
| `GET` | `/api/Reservation/GetRoomTraiffDetails` | PropertyCode (query) |
| `GET` | `/api/Reservation/GetCompanyTraiffDetails` | PropertyCode (query) |
| `GET` | `/api/Reservation/GetCombinedReservationDetails` | PropertyCode (query) |
| `POST` | `/api/Reservation/CreateReservationDetail` | ReservationRequestModel |
| `POST` | `/api/Reservation/BookingCancellationDetail` | BookingCancellationModel |
| `GET` | `/api/Reservation/GetGuestSearchList` | SearchingName (query), PropertyCode (query) |
| `GET` | `/api/Reservation/GetReservationCompleteDetails` | GuestCode (query), ReservationNo (query), PropertyCode (query) |

Send a JSON object to `CreateReservationDetail` with `Content-Type: application/json`. In that object, `bookingDetail` accepts one booking object or a nonempty array of booking objects.

```json
{
  "propertyCode": "ABCH1",
  "branchCode": "BR001",
  "userCode": 1,
  "pmscms": "PMS",
  "checkInDate": "2026-12-02",
  "checkOutDate": "2026-12-04",
  "checkInTime": "14:00:00",
  "checkOutTime": "11:00:00",
  "noofDays": 2,
  "guestDetail": { "guestName": "Arjun Rao" },
  "bookingDetail": {
    "roomCode": "DLX",
    "roomType": "Deluxe King",
    "noofRoom": 2,
    "noofAdult": 2,
    "traiff": 2750.25,
    "netpayable": 2750.25
  }
}
```

For multiple booking rows, set `bookingDetail` to an array of objects with the same fields. `noofRoom` specifies how many rooms the row represents. The backend converts a single object to a one-element array for storage. Missing, empty, null, or string-valued booking details return HTTP 400.

Reservation routes require a bearer token. Supply 1–366 days and a valid start date to the availability routes. The chart returns consecutive dates. Room availability subtracts overlapping confirmed reservations and checked-in inventory by date. Departure releases capacity. A same-day stay counts once.

Creation and edits check the configured allocation for every requested room type and night. HTTP 409 means the booking exceeds capacity for at least one room type and night, or the room type has no active allocation. The entire request rolls back. Refresh availability before resubmitting. To update existing room rows in place, include the matching `reservationSlaveId` and `forEverId` for each row.

For an amendment, send `isAmend: true`, the original `reservationNo`, and the full replacement booking detail. The reservation must be active and unconverted. Existing advances remain attached to it. Use the Advance API to record additional payments. Reservation writes use the JWT user and require active membership in the requested property and branch. A missing reservation or mismatched guest returns HTTP 404 from the details route.

To cancel, send the reservation number as `moduleCode`, along with `guestCode`, `propertyCode`, `branchCode`, `cancelDate`, and `cancelTime`. The inventory release and cancellation record commit together. An unknown reservation or wrong guest returns HTTP 404, and a repeat or already-converted reservation returns HTTP 409. Any recorded refund amount must be within the reservation's recorded advance total.

### CheckIn

Front-desk check-in and active-stay queries. The [check-in scenarios](hms-check-in-scenarios.md) contain complete single and group request examples and BR001 verification results.

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `POST` | `/api/CheckIn/CreateCheckInDetail` | CheckInRequestModel |
| `POST` | `/api/CheckIn/CreateGroupCheckIn` | GroupCheckInRequest |
| `GET` | `/api/CheckIn/GetActiveCheckInList` | propertyCode (query) |
| `GET` | `/api/CheckIn/GetCheckInDetails` | propertyCode (query), checkInNo (query) |
| `POST` | `/api/CheckIn/ExtendStay` | ExtendStayRequest |
| `POST` | `/api/CheckIn/AmendStayDeparture` | AmendStayDepartureRequest |
| `GET` | `/api/CheckIn/GetStayRates` | propertyCode (query), checkInNo (query) |
| `POST` | `/api/CheckIn/AmendStayRate` | AmendStayRateRequest |
| `GET` | `/api/CheckIn/GetStayExtraBedHistory` | propertyCode (query), checkInNo (query) |
| `POST` | `/api/CheckIn/SetStayExtraBed` | SetStayExtraBedRequest |
| `POST` | `/api/CheckIn/MoveStayRoom` | MoveStayRoomRequest |
| `GET` | `/api/CheckIn/GetRoomMoveHistory` | propertyCode and checkInNo (query, required) |
| `POST` | `/api/CheckIn/SetComplimentaryStay` | SetComplimentaryStayRequest |
| `GET` | `/api/CheckIn/GetComplimentaryStayHistory` | propertyCode and checkInNo (query, required) |

Walk-ins and group walk-ins require both a vacant room assignment and capacity for the room type on each stay night. Confirmed reservations count against that capacity even when a physical room is still marked vacant. If any room fails either check, HTTP 400 returns the error and the entire check-in rolls back.

For a group walk-in, send `checkInType: "Group"` and include one `bookingDetail` object per assigned room in the same request. For a group reservation conversion, send `checkInType: "Reservation"` and `reservationNo`. Convert all still-reserved rooms of each selected room type in one request. Other room types on the same reservation can be checked in separately.

`CreateCheckInDetail` accepts one stay document. Separate calls with the same `groupCode` commit independently. A top-level array returns HTTP 400 on that route.

#### Multiple separate stays in one group request

Apply [014-HMS-GroupCheckIn.sql](../DataBase/014-HMS-GroupCheckIn.sql) before calling `CreateGroupCheckIn`. Send one object with `propertyCode`, `branchCode`, a client-generated UUID in `requestId`, and 2–20 `stays`. Each stay uses the regular check-in guest, date, time, and booking fields. Omit check-in and GRC numbers so the server can generate a separate pair for each stay. Provide `groupCode` once on the wrapper if the group already has one. The server generates a shared code when the field is omitted.

```json
{
  "propertyCode": "ABCH1",
  "branchCode": "BR001",
  "requestId": "18797f65-f25f-4149-b5a8-0663ee0882fc",
  "stays": [
    {
      "checkInDate": "2026-12-01",
      "checkInTime": "12:30:00",
      "checkOutDate": "2026-12-02",
      "checkOutTime": "11:00:00",
      "noofDays": 1,
      "guestDetails": [{ "guestName": "QA Group Guest One", "guestNation": "INDIA", "isPrimaryGuest": true }],
      "bookingDetail": [{ "roomNo": "HMS-SAMPLE-RM-02", "roomCode": "HMS-SAMPLE-RT-02", "roomType": "Superior Twin", "noofRoom": 1, "noofAdult": 1, "planCode": "EP", "traiff": 0 }]
    },
    {
      "checkInDate": "2026-12-01",
      "checkInTime": "12:30:00",
      "checkOutDate": "2026-12-02",
      "checkOutTime": "11:00:00",
      "noofDays": 1,
      "guestDetails": [{ "guestName": "QA Group Guest Two", "guestNation": "INDIA", "isPrimaryGuest": true }],
      "bookingDetail": [{ "roomNo": "HMS-SAMPLE-RM-03", "roomCode": "HMS-SAMPLE-RT-03", "roomType": "Deluxe King", "noofRoom": 1, "noofAdult": 1, "planCode": "EP", "traiff": 0 }]
    }
  ]
}
```

Use this route for new walk-in stays with at most 50 rooms across the group. Each room number may appear once in the entire request. Use the existing reservation conversion workflow for reserved rooms. All stays, guest writes and room assignments commit together. HTTP 201 returns `data.requestId`, `data.groupCode`, and `data.stays` in request order, with `checkInNo`, `grcNo`, and `roomNumbers` for each stay. Use those check-in numbers for stay details and checkout.

On a timeout, repeat the same body and UUID. HTTP 200 returns the saved result. Reusing a committed UUID with changed valid inputs returns HTTP 409. HTTP 400 covers invalid input and unavailable rooms and leaves the group unposted. Stay-level errors prefix `message` with the one-based stay position. HTTP 401 covers missing authentication and HTTP 403 covers a branch mismatch or a caller without active membership in the property.

Keep `bookingDetail` and `guestDetails` free of `null` items. When both times are supplied for a same-day stay, `checkOutTime` must be at or after `checkInTime`. Invalid values return HTTP 400.

Both active-stay reads require an active user for the requested property and the JWT branch. HTTP 403 means the user lacks that membership. Group details return one row per occupied room under the same check-in number. Details return HTTP 404 when the authorized property and branch have no active rooms for that check-in number.

Form C rows may omit `arrivalDetails.hotelArrivalTime` when the time is unavailable. To save check-in charges or special instructions, set `isCheckInExtraCharged` or `isSpecialInstruction` and include the corresponding `checkInChargeDetail` or `instructionDetail` array. The server uses the created check-in number to link those rows to the stay.

Stay extensions require [007-HMS-StayExtensions.sql](../DataBase/007-HMS-StayExtensions.sql). Send `propertyCode`, `checkInNo`, the current `expectedDepartureDate`, and the requested `newDepartureDate` in `YYYY-MM-DD` format. Each request can add 1–365 nights. The API extends all occupied rooms on the stay together when they share a departure date. It checks capacity on each added night against unconverted reservations and other stays.

HTTP 200 returns `data.checkInNo`, `data.departureDate`, and `data.roomCount`. Retrying an already-applied date returns HTTP 200. An inactive or missing stay returns HTTP 404. Stale dates, mismatched inventory, or insufficient capacity return HTTP 409. Refresh the stay details and room availability before retrying after a conflict.

Use `AmendStayDeparture` to shorten a stay or correct its planned departure time. The caller needs the `AMEND_STAY` operation permission. Read `departureDate` and `departureTime` from `GetCheckInDetails` first. Send `propertyCode`, `checkInNo`, `expectedDepartureDate`, `expectedDepartureTime`, `newDepartureDate`, and `newDepartureTime`. Use `YYYY-MM-DD` and `HH:mm:ss`. Send `expectedDepartureTime: null` when the saved time is blank. The new date can be today or a future date on or before the current departure. Use `ExtendStay` to add nights.

HTTP 200 returns the applied `checkInNo`, `departureDate`, `departureTime`, and `roomCount`. The update applies to all occupied rooms on the stay and updates the held inventory and registration. HTTP 403 means the grant is missing. HTTP 404 means the stay is missing or inactive. HTTP 409 means the prior departure no longer matches, the new time precedes arrival, or inventory is inconsistent. An identical retry returns the current result.

#### Stay rate amendments

Install [017-HMS-StayRateAmendments.sql](../DataBase/017-HMS-StayRateAmendments.sql) before deploying this API. Both rate routes require the `TARIFF_RATES` operation permission and active membership in the JWT branch and requested property. A user-specific grant or denial takes precedence over the role grant.

Call `GetStayRates` to get `data.rooms` and `data.changes`. Each room includes its stable `checkInSlaveId`, room number, dates, original tariff, saved nightly discount, and active status. Find the expected tariff for an effective date by taking the last change on or before that date for the selected ID. Use the original tariff when no change applies. Changes are returned in effective-date and change-ID order. History remains available after checkout.

```json
{
  "propertyCode": "ABCH1",
  "checkInNo": "CI-000123",
  "checkInSlaveId": 123,
  "effectiveDate": "2026-12-02",
  "expectedTariff": 2200.00,
  "newTariff": 2450.00,
  "requestId": "b4368439-8492-4121-8c44-a079160ea34c",
  "reason": "Rate adjustment approved by the duty manager"
}
```

Choose an active room on a direct-pay EP stay with a tax-exclusive tariff. The date can be today in Indian Standard Time or a later billable night within the scheduled stay. For an overnight stay, the departure date is excluded. For a same-day stay, the arrival date is eligible. Enter a nonnegative tariff with up to four decimal places that covers the saved nightly discount. The amended rate applies from that date through the night before any later scheduled change for the same room. Earlier nights and other rooms retain their rates. Complimentary nights still bill at zero.

HTTP 201 records an amendment and returns its `changeId`, `requestId`, room, effective date, previous and new tariffs, reason, actor, and UTC timestamp. An identical retry returns that record with HTTP 200. HTTP 400 means invalid input. HTTP 403 means the caller lacks membership or permission. HTTP 404 means the stay or active room was not found. HTTP 409 means the expected tariff is stale, the date or pricing is ineligible, or the same UUID was used with different details. Refresh `GetStayRates` before resubmitting a stale rate. Estimates, bill previews, checkout, and the room-revenue audit use the effective rate for each charge date. Posted bills and closed audits keep their recorded totals.

#### Extra beds

Apply [018-HMS-StayExtraBeds.sql](../DataBase/018-HMS-StayExtraBeds.sql) before deploying this API. Both routes require the `EXTRA_BED` permission and active property membership. Get each room's stable `checkInSlaveId` from `GetCheckInDetails`. Call `GetStayExtraBedHistory` with the property and check-in number. For each room and charge date, use the latest `changeId` to find the current quantity. An empty history means no beds have been scheduled.

```json
{
  "propertyCode": "ABCH1",
  "checkInNo": "CI-000123",
  "checkInSlaveId": 123,
  "chargeDate": "2026-12-02",
  "expectedQuantity": 0,
  "quantity": 1,
  "requestId": "49774289-b8ea-4063-9716-f9da6dc31327"
}
```

Schedule beds for one room and one night per request. The date must be today in hotel time or a later scheduled night. Use the arrival date for a same-day stay. Both quantity fields accept whole numbers from 0 to 99. Send the current quantity in `expectedQuantity`, or zero for a new date. Send `quantity: 0` with the current nonzero quantity to cancel. Adding beds snapshots the room type's extra-adult rate. Changing or cancelling a positive quantity retains the saved unit rate. A booking after cancellation uses the current master rate.

HTTP 201 returns the saved change, including quantity, unit rate, actor, and UTC timestamp. An exact retry returns HTTP 200. A stale quantity, an ineligible date, a missing rate, or a reused UUID with changed inputs returns HTTP 409. An inactive or unknown room returns HTTP 404. Invalid inputs return HTTP 400. Missing permission or membership returns HTTP 403.

Bill previews and checkout include extra beds on the dates billed for each room. `folio.roomEstimate.lines` includes `extraBedQuantity`, `extraBedUnitRate`, and `extraBedSubtotal`. The room estimate also returns the combined `extraBedSubtotal`. The nightly total and tax already account for the beds. The tax service uses the configured room and extra-bed rules. Posted PDF and Excel files list the beds included in those totals. Scheduling outside the dates billed by checkout does not create a charge.

#### Room moves

Room moves require [016-HMS-CrossTypeRoomMoves.sql](../DataBase/016-HMS-CrossTypeRoomMoves.sql) after upgrade 008. Send `propertyCode`, `checkInNo`, `sourceRoomDetailId`, `destinationRoomDetailId`, a UUID `requestId`, and an optional `reason`. Use the housekeeping grid to find room IDs. The destination must be a vacant primary room, and the source must still belong to the specified stay.

By default, the destination must have the same room type. To change room type, send `allowRoomTypeChange: true` and a nonblank `reason`. The caller needs the Room Shifting permission. The stay must be direct-pay EP with tax-exclusive room types. The destination must accommodate the guests and have capacity through the scheduled stay. The saved tariff and discount are preserved. For a group stay, only the selected room and its inventory move.

The first successful request returns HTTP 201. An identical retry with the original UUID returns HTTP 200. HTTP 400 indicates invalid input. HTTP 403 indicates missing property membership or permission. HTTP 409 indicates an unavailable destination, inconsistent inventory, unsupported pricing, or a UUID reused with different details. Move history returns the original type in `roomCode` and the new type in `destinationRoomCode`. For older same-type moves both fields contain the same code.

HTTP 201 returns the move ID, check-in number, both room numbers, and move time. An identical retry returns HTTP 200. Missing or out-of-scope records return HTTP 404. A stale source, unavailable destination, or changed details for an existing request ID return HTTP 409. A successful move puts the vacated room in the housekeeping queue. The billing preview labels nightly charges with the current room assignment. Use the history endpoint for the chronological room assignments, most recent move first.

#### Complimentary stays

Complimentary stay changes and history require the active user's House Guest (`HOUSE_GUEST`) permission and [009-HMS-ComplimentaryStays.sql](../DataBase/009-HMS-ComplimentaryStays.sql). The API uses the JWT branch, user, and role. A user-specific permission takes precedence over the role permission.

Send the following body to mark the stay complimentary. Send `isComplimentary: false` with a new `requestId` and a reason to resume the recorded tariff. Select today in Indian Standard Time or a future billable night within the active stay. Each change affects all rooms on that check-in from the selected date through the next effective change. When multiple changes share an effective date, the largest `changeId` takes precedence.

```json
{
  "propertyCode": "ABCH1",
  "checkInNo": "CI-000123",
  "effectiveDate": "2026-11-28",
  "isComplimentary": true,
  "reason": "Service recovery approved by duty manager",
  "requestId": "5b4dc0c5-b204-4747-846c-1a17cf586744"
}
```

HTTP 201 returns the audit entry in `data` with `changeId`, `requestId`, `checkInNo`, `effectiveDate`, `isComplimentary`, `reason`, `changedAt` (IST), and `userCode`. Resend the same UUID and body after a timeout to retrieve the original entry with HTTP 200. Missing inputs or an empty UUID return HTTP 400. A missing grant returns HTTP 403, a missing or inactive stay returns HTTP 404, and an ineligible date or changed details for a reused UUID return HTTP 409. History returns an array of the same entries, newest recorded first, or an empty array if there are no entries. Refresh the folio preview after an accepted change.

### TaxCalculation

Dynamic tax calculation for the supplied amounts and effective date.

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `POST` | `/api/TaxCalculation/CalculateDynamicTaxes` | TaxCalculationRequestDto |

### FileStorage

Authenticated image and PDF upload, listing, download, and deletion. Each request is scoped to its property and the branch in the JWT.

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `GET` | `/api/FileStorage/GetFileStorageList` | TableCode (query), PropertyCode (query) |
| `GET` | `/api/FileStorage/GetFileStorageById` | FileId (query), TableCode (query), PropertyCode (query) |
| `POST` | `/api/FileStorage/UploadImageFile` | Multipart form |
| `DELETE` | `/api/FileStorage/DeleteImageFileDetail` | FileId (query), TableCode (query), PropertyCode (query) |

- Send `File`, `ReferenceCode`, `ReferenceType`, `TableCode`, `PropertyCode`, and `BranchCode` as multipart form fields. `FileCategory` is optional. The server gets `UserCode` from the JWT.
- The file limit is 20 MiB. Accepted images are JPEG (`.jpg`, `.jpeg`), PNG (`.png`), and WebP (`.webp`). The legacy `.img` extension accepts these same image formats. Images up to 40 megapixels are decoded and saved as JPEG with a maximum width and height of 1200 pixels. PDFs (`.pdf`) must have a PDF header and end marker and are stored byte for byte.
- Upload returns HTTP 200 with a numeric metadata ID in `data`. Use the list response to obtain the GUID `fileId` for downloads and deletes. Download returns binary data as `image/jpeg` or `application/pdf` for new uploads and supports HTTP 206 byte ranges.
- Invalid files return HTTP 400. A successful delete returns HTTP 200 and removes the attachment and its metadata. Repeated deletes and downloads of deleted files return HTTP 404.

### Locations

Country and state lookups.

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `GET` | `/api/Locations/countries` | None |
| `GET` | `/api/Locations/states/{countryCode}` | countryCode (path) |

### GST

GST verification.

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `GET` | `/api/GST/GSTVerification` | GSTIn (query), PropertyCode (query) |

### ProductLicence

Existing licensing endpoints.

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `GET` | `/api/ProductLicence/GetProductLicenceKey` | branchcode (query) |
| `POST` | `/api/ProductLicence/SaveProductLicenceKey` | InsertProductLicenceModel |
| `POST` | `/api/ProductLicence/decode` | EncodedProductkey (query) |

### Billing

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `POST` | `/api/Billing/GetRoomChargeEstimate` | RoomChargeEstimateRequest |
| `POST` | `/api/Billing/GetStayFolioPreview` | RoomChargeEstimateRequest |
| `POST` | `/api/Billing/GetBillPreview` | BillPreviewRequest |
| `POST` | `/api/Billing/GetCheckoutPreview` | CheckoutPreviewRequest |
| `POST` | `/api/Billing/GetNoonCheckoutPreview` | NoonCheckoutPreviewRequest |

Send `propertyCode`, `checkInNo`, and `isForeignOrInterstateClient` in the JSON body. The JWT supplies the branch. HTTP 200 returns room-by-date lines and tariff, tax, and estimated totals in `data`. HTTP 404 indicates that the stay has no active rooms in the requested property and branch.

Use this endpoint for an indicative room tariff and tax display. It uses the recorded tariff, scheduled extra beds, and scheduled stay dates, charging arrival through the night before departure, with one charge for a same-day stay. The estimate excludes discounts, posted charges, advances, package adjustments, and legacy checkout-time rules. Use the checkout preview for settlement.

Each room line includes `isComplimentary`. Complimentary nights have zero `tariff`, `tax`, and `total` in both previews. The original tariff remains available for subsequent paid nights. Posted charges and payment information retain their existing treatment. Until the complimentary-stay migration is applied, estimates use saved tariffs and return `isComplimentary: false`.

The folio preview takes the same body and requires [004-HMS-FolioCharges.sql](../DataBase/004-HMS-FolioCharges.sql), [005-HMS-AdvanceAllocation.sql](../DataBase/005-HMS-AdvanceAllocation.sql), and [006-HMS-AdvanceRefunds.sql](../DataBase/006-HMS-AdvanceRefunds.sql). It returns the `roomEstimate`, posted `housekeepingCharges`, `housekeepingSubtotal`, and `estimatedTotalBeforeHousekeepingTax` in `data`. That estimate includes room tax and the full amount of any charges posted at check-in.

`checkInCharges` lists one row per charge linked to the active stay, including `chargeId`, `category`, `description`, `quantity`, `rate`, `subtotal`, `taxAmount`, `total`, and `postedAt`. Show `checkInChargeSubtotal`, `checkInChargeTaxTotal`, and `checkInChargeTotal` as the corresponding sums. Each row uses its saved net amount and tax. When an older row has no saved net amount, the preview uses its subtotal plus tax. If its subtotal is also missing, it uses quantity multiplied by rate when available. Reservation-only charges enter the stay folio when explicitly linked during check-in. Each check-in charge is added once across all rooms and nights.

`housekeepingTaxes` lists one result per posted charge, keyed by `chargeId`. The server uses the recorded tax code, charge subtotal, posting date, and the request's interstate flag to select active tax descriptions. Each calculated row includes `taxTotal` and rate components. A row with no applicable configuration has status `missingRule`. An absent rate, negative rate, or overlapping component rule has status `invalidRule`. When any row has unresolved tax, `housekeepingTaxTotal` and `estimatedTotalIncludingHousekeepingTax` are both null. These are preview figures based on the available tax configuration. Final checkout totals are pending.

The preview also returns `stayAdvanceReceipts` and `recordedStayAdvanceTotal` for receipts posted directly to the stay or explicitly allocated to it. `recordedStayRefundTotal` is the sum of refunds recorded against those receipts, and `netStayAdvanceTotal` subtracts that amount from the gross advance total. Receipts for the originating reservation without a stay assignment appear separately. A receipt allocated to another stay is excluded.

For the bill preview, send all three fields in the JSON body.

```json
{
  "propertyCode": "ABCH1",
  "checkInNo": "CI-000123",
  "isForeignOrInterstateClient": false
}
```

HTTP 200 returns the following fields in `data`.

| Field | Use |
| --- | --- |
| `checkInNo`, `folio` | Use `folio.roomEstimate.lines` to show room nights, saved monetary discounts, extra beds, and calculated tax. Complimentary room nights have zero room tariff and discount. Any scheduled extra beds and their applicable tax still contribute to the total. |
| `grandTotal`, `advanceCredit` | The grand total includes linked check-in charges, posted housekeeping charges, and applicable tax. Advance credit is the net amount linked to this stay, including applicable transfers and refunds. Unassigned reservation receipts are shown in the folio for reference. |
| `netBalance`, `roundedNetBalance`, `roundingAdjustment` | The net balance subtracts the credit and rounds to two decimals. The rounded balance uses nearest rupee with midpoint-to-even rounding. The adjustment equals rounded balance minus net balance. |
| `amountDue`, `overpayment`, `amountInWords` | Use the rounded amount due or overpayment and display the signed rounded balance in rupees as words. |

Missing inputs return HTTP 400, a missing active stay returns HTTP 404, and a saved nightly discount outside the tariff returns HTTP 409. When housekeeping tax is unresolved, the folio shows the affected lines and the grand total and balance fields are null. `GetBillPreview` uses scheduled nights and saved room discounts.

#### Checkout date and time previews

Use `GetCheckoutPreview` for the standard arrival-time policy and `GetNoonCheckoutPreview` for the noon policy. The frontend selects the route for the property's policy and sends the proposed checkout date and time in hotel-local time. The branch comes from the JWT.

```json
{
  "propertyCode": "ABCH1",
  "checkInNo": "CI-000123",
  "isForeignOrInterstateClient": false,
  "checkoutDate": "2026-12-02",
  "checkoutTime": "13:00:00"
}
```

Both routes return the same `BillPreviewDto` as `GetBillPreview`. The server uses each active room's saved arrival date and time and the stay's saved grace period.

- **Standard policy.** Same-day checkout bills one night. On a later day, the server bills the calendar date difference and adds one night when the difference between the checkout and arrival clock times, rounded to a whole minute, exceeds the saved grace period. An arrival at 14:00 with one hour of grace bills one night at 15:00 the following day and two at 15:01. The legacy calculation also preserves a next-day exception for a departure during the midnight hour with certain fractional grace settings.
- **Noon policy.** The cutoff uses the checkout hour and treats a saved grace period under one hour as zero. With one hour of grace, 12:59:59 on the checkout date is before the cutoff and 13:00:00 is at the cutoff. A room checked in before noon that day incurs two room nights at the cutoff. For a checkout on a later date, a room checked in before noon adds one billable night to the date difference before the cutoff and two at or after it. A room checked in at or after noon adds zero before the cutoff and one at or after it.

HTTP 400 covers missing or malformed inputs, checkout before any active room's arrival, and previews over 366 billed nights per room. HTTP 404 means the stay has no active rooms in the requested property and branch. HTTP 409 covers missing saved arrival time, missing or negative saved grace, or an invalid saved room discount.

These requests calculate a preview using the folio's scheduled extra beds, posted charges, and advances. The CheckOut module posts supported tax-exclusive EP stays for direct payment or bill-to-company. Package rates and extra-person charges beyond scheduled extra beds remain pending.

### CheckOut

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `POST` | `/api/CheckOut/PostCheckout` | PostCheckoutRequest |
| `GET` | `/api/CheckOut/GetPostedCheckout` | propertyCode and checkInNo (query, required) |
| `GET` | `/api/CheckOut/GetPostedCheckoutHistory` | propertyCode, fromDate, toDate (query, required), pageSize, beforeCheckoutId (query, optional) |
| `POST` | `/api/CheckOut/CorrectPostedCheckoutPayments` | CorrectPostedCheckoutPaymentsRequest |
| `GET` | `/api/CheckOut/GetPostedCheckoutPaymentCorrections` | propertyCode and checkoutId (query, required) |
| `GET` | `/api/CheckOut/GetCompanyCheckoutBalance` | propertyCode and companyCode (query, required), pageSize and beforeCheckoutId (query, optional) |
| `POST` | `/api/CheckOut/PostCompanyCheckoutReceipt` | PostCompanyCheckoutReceiptRequest |
| `GET` | `/api/CheckOut/GetCompanyCheckoutReceipts` | propertyCode and checkoutId (query, required) |
| `POST` | `/api/CheckOut/ReverseCompanyCheckoutReceipt` | ReverseCompanyCheckoutReceiptRequest |
| `POST` | `/api/CheckOut/VoidCompanyCheckout` | VoidCompanyCheckoutRequest |
| `GET` | `/api/CheckOut/DownloadPostedBillPdf` | propertyCode and checkInNo (query, required) |
| `GET` | `/api/CheckOut/DownloadPostedBillExcel` | propertyCode and checkInNo (query, required) |

Install [checkout upgrade 011](../DataBase/011-HMS-Checkout.sql), [checkout payments upgrade 015](../DataBase/015-HMS-CheckoutPayments.sql), [stay rates upgrade 017](../DataBase/017-HMS-StayRateAmendments.sql), [extra beds upgrade 018](../DataBase/018-HMS-StayExtraBeds.sql), [payment corrections upgrade 019](../DataBase/019-HMS-CheckoutPaymentCorrections.sql), and [company checkout upgrade 020](../DataBase/020-HMS-CompanyCheckout.sql). Posting checkout, reading posted bills, and exporting bills require the active user's Guest Check-Out (`GUEST_CHECKOUT`) permission. A user-specific permission takes precedence over a role grant. The JWT supplies the branch, user, and role.

Before posting, use the billing preview route that matches the hotel's policy. Send the same property, stay, tax selection, and hotel-local checkout date and time. Use whole seconds and a fresh UUID for `requestId`. Send `useNoonPolicy: true` for the noon calculation. For a positive balance, send the amount actually received, the active `paymentMainModeId` for Cash, Card, UPI, Online, or Cheque, and an optional active `paymentSubModeId` belonging to that main mode. For a zero balance, send `amountReceived: 0` and omit both payment IDs.

```json
{
  "propertyCode": "ABCH1",
  "checkInNo": "CI-000123",
  "checkoutDate": "2026-11-30",
  "checkoutTime": "11:00:00",
  "isForeignOrInterstateClient": false,
  "useNoonPolicy": false,
  "requestId": "fa591c46-4392-4351-8839-a15397308996",
  "amountReceived": 1850,
  "paymentMainModeId": 1
}
```

The API recalculates the bill within the checkout transaction and compares its rounded amount due to `amountReceived` for direct payment. It records the bill snapshot and checkout payments or company charge, releases the stay's inventory, and marks all assigned rooms dirty. Use tax-exclusive EP stays and resolve unassigned reservation advances or overpayments before checkout. Package and tax-inclusive tariffs, separate sub-bills, and fiscal invoicing remain pending.

#### Split payments on one checkout bill

For a payment across more than one method, omit the top-level payment mode fields and send up to 10 `payments` entries. Each entry accepts `amount`, `paymentMainModeId`, and optional `paymentSubModeId`. Use active mode IDs from the property's payment masters. Each amount must be positive, have at most two decimal places, and contribute to a sum equal to `amountReceived`. A checkout for zero accepts an empty list. The original top-level mode fields are still accepted for single-payment requests.

```json
{
  "propertyCode": "ABCH1",
  "checkInNo": "CI-000123",
  "checkoutDate": "2026-12-01",
  "checkoutTime": "11:00:00",
  "isForeignOrInterstateClient": false,
  "useNoonPolicy": false,
  "requestId": "ab6e4bfa-cc00-4f02-8270-93f9a1cfed3a",
  "amountReceived": 1850,
  "payments": [
    { "amount": 1000, "paymentMainModeId": 1 },
    { "amount": 850, "paymentMainModeId": 2 }
  ]
}
```

Posting and both saved-bill reads return `payments` with the amount, mode ID and name, and optional submode ID and name for each payment. For a split, the top-level mode fields are null. A single payment, including an older checkout, appears in the list and keeps its top-level mode fields. A zero-balance checkout returns an empty list. Preserve the payment order, allocations, and request UUID on retry. HTTP 400 covers invalid entries, totals, or mode IDs. HTTP 409 covers a mismatch against the bill or a changed allocation under a committed request UUID. The PDF includes a payment breakdown for split settlements, and the Excel file includes a `Payments` sheet.

HTTP 201 returns `checkoutId`, `checkInNo`, `requestId`, `checkoutAt` (hotel-local), `useNoonPolicy`, `roomCount`, `amountReceived`, payment mode IDs and labels, the saved `bill`, `postedAtUtc`, and `userCode` in `data`. Repeating the original body and UUID returns HTTP 200 with the same saved checkout. A different payload with the same UUID or a different UUID for the same posted stay returns HTTP 409. Other conflicts include mismatched amounts, unsupported rates, unresolved tax or advances, and inconsistent inventory. HTTP 400 covers invalid input, future checkout times, and invalid payment modes. HTTP 403 indicates missing permission. HTTP 404 indicates a missing active stay on POST or a missing posted record on GET. Use the GET route after checkout to retrieve the saved bill by check-in number.

For history, send `fromDate` and `toDate` as `YYYY-MM-DD` with an inclusive range of up to 366 hotel-local checkout dates. `pageSize` defaults to 50 and accepts 1–100. HTTP 200 returns `data.items` in descending checkout ID order and `data.nextBeforeCheckoutId`. For the next page, send that ID as `beforeCheckoutId` with the same dates and property. A null cursor ends pagination. An empty result has `items: []`. Each row contains `checkoutId`, `checkInNo`, `checkoutAt`, `roomCount`, `grandTotal`, `advanceCredit`, `amountReceived`, `payments`, and the legacy payment labels for single payments.

For the downloadable statement, send the check-in number and property with a bearer token. HTTP 200 returns `application/pdf` with attachment filename `checkout-{checkoutId}.pdf`. Fetch it as a blob or byte stream. It shows the saved settlement, room lines, linked charges, and advances. The draft previews remain available through the Billing module. Fiscal invoicing is pending. Both routes require the Guest Check-Out permission and return HTTP 403 when the grant is missing. The PDF route returns HTTP 404 when the posted bill does not exist in the requested property and branch.

`DownloadPostedBillExcel` uses the same query and permission. The attachment is `checkout-{checkoutId}.xlsx` with media type `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`. It includes settlement and room charges, plus sheets for check-in and housekeeping charges when present.

#### Posted payment corrections

Both correction routes require active membership in the property and the `PAYMENT_MODE` permission. Use `GetPostedCheckout` to obtain the `checkoutId`, `amountReceived`, `payments`, and `paymentCorrectionId`. Send the current `paymentCorrectionId` as `expectedCorrectionId`, with zero before the first correction. Supply the complete replacement breakdown with one to ten positive payments at currency precision. The total must equal the amount originally received. Use active payment modes and optional submodes from the same property and branch. Advance-only or zero-balance checkouts have no payment to correct.

```json
{
  "propertyCode": "ABCH1",
  "checkoutId": 123,
  "expectedCorrectionId": 0,
  "payments": [
    { "paymentMainModeId": 2, "amount": 1850 }
  ],
  "requestId": "a6054289-2a0c-4f98-bce0-b4ef08de309f",
  "reason": "Corrected the tender to match the payment terminal receipt"
}
```

HTTP 201 returns the new correction ID, prior correction ID, previous and replacement payments, reason, actor, and UTC time. An exact retry returns its saved record with HTTP 200. HTTP 400 covers invalid input or payment modes. HTTP 403 means membership or permission is missing. HTTP 404 means the checkout does not exist in the requested property and branch. HTTP 409 covers a changed total, stale revision, unchanged breakdown, or a request UUID reused with different details.

Posted bill detail, history, PDF, and Excel show the effective breakdown and correction ID. The correction history returns every revision in order and is empty before the first revision. The original checkout retry still returns its original receipt. Refresh posted bill detail for the current breakdown. Corrections preserve the bill, payment total, and room state.

#### Bill-to-company checkout and receipts

Use the standard or noon checkout preview first. For a tax-exclusive EP stay associated with one active company, post checkout with the same bill inputs, `billToCompanyCode` set to that company, and `amountReceived: 0`. Omit checkout payment modes and lines. The server uses the saved room tariff, applies linked advances, charges the positive remaining rounded balance to the company, and releases the rooms in the same transaction. The checkout response, detail, and history return the original charge in `companyCharge`. PDF and Excel show the same charge. When `companyCharge` is present, display the bill as charged to the company and use the company balance endpoint for the current collectible amount. An exact retry with the same UUID returns HTTP 200 and the original checkout. A mismatched or inactive company, mixed-company stay, unsupported tariff, or zero company balance returns HTTP 409.

`GetCompanyCheckoutBalance` requires `GUEST_CHECKOUT` and returns total `chargedAmount`, `collectedAmount`, and `outstandingAmount` for the company's HMS checkout invoices. Each invoice includes the same figures and its `checkoutId`. Totals cover all company checkout invoices independently of the page. Use the response's `nextBeforeCheckoutId` as `beforeCheckoutId` for the next page. An active company with no invoices returns zero totals and an empty list. The balance uses HMS checkout invoices and receipts. Legacy opening balances and external receivables are outside these figures.

`PostCompanyCheckoutReceipt` requires `PAYMENT_MODE`. Record one payment per receipt with an active property payment mode and optional submode. Get the invoice's current `outstandingAmount` from the balance endpoint. Use it as `expectedOutstandingAmount`.

```json
{
  "propertyCode": "ABCH1",
  "checkoutId": 123,
  "expectedOutstandingAmount": 1850,
  "payment": { "paymentMainModeId": 2, "amount": 500 },
  "requestId": "aa166643-be86-4746-be8d-27941c538d29",
  "reference": "Bank receipt 48312"
}
```

HTTP 201 returns the receipt ID, prior and remaining outstanding amounts, payment, and audit details. An exact retry returns HTTP 200 and the saved receipt. Invalid payment input returns HTTP 400. HTTP 403 indicates missing membership or permission. HTTP 404 means the checkout is missing or has no company charge in the property and branch. HTTP 409 covers a stale balance, overpayment, or a UUID reused with changed details. `GetCompanyCheckoutReceipts` requires `GUEST_CHECKOUT` and returns saved receipts for the invoice in posting order. Receipts reduce the company balance and leave the original posted bill intact.

#### Reverse a company receipt

Install [company receipt reversal upgrade 021](../DataBase/021-HMS-CompanyReceiptReversals.sql) after upgrade 020. Company balance, receipt history, and receipt posting use the reversal ledger. `ReverseCompanyCheckoutReceipt` requires `PAYMENT_MODE` in the receipt's property and JWT branch.

Use `GetCompanyCheckoutReceipts` to select the original `receiptId`, and send the invoice's current `outstandingAmount` from `GetCompanyCheckoutBalance` as `expectedOutstandingAmount`. Send zero when the invoice is fully paid. Each reversal restores the full original receipt amount to the invoice balance. Use this endpoint to record an accounting reversal in HMS after any required external payment action.

```json
{
  "propertyCode": "ABCH1",
  "receiptId": 123,
  "expectedOutstandingAmount": 0,
  "requestId": "75da9e56-a0c0-4341-ab04-da180e46e3d0",
  "reason": "Duplicate collection confirmed by accounts"
}
```

HTTP 201 returns the reversal ID, amount, prior and new outstanding balances, reason, actor, and UTC timestamp. An exact retry returns the original reversal with HTTP 200. HTTP 400 covers invalid input. HTTP 403 indicates missing permission or property membership. HTTP 404 means the receipt is absent in this property and branch. HTTP 409 covers a stale balance, an already reversed receipt, or a UUID reused with different details.

Receipt history returns an optional `reversal` object on the original receipt. The receipt's original payment and balance fields describe the transaction when it was posted. Use the balance endpoint for the current collectible amount. The company account totals exclude reversed receipts, and a replacement collection can be posted against the restored balance.

#### Void a company checkout

Install [company checkout void upgrade 022](../DataBase/022-HMS-CompanyCheckoutVoids.sql) before deploying this build. The upgrade registers the `CHECKOUT_VOID` operation. Grant it to the authorized role or user through User Access. Reads of posted bills retain their existing Guest Check-Out permission.

Send the posted `checkoutId`, `propertyCode`, a non-empty UUID `requestId`, and a `reason` to `VoidCompanyCheckout`. Example request fields are `{"propertyCode":"ABCH1","checkoutId":123,"requestId":"fb0be2ee-d0d9-4f0b-a5dd-540c315623a6","reason":"Issued against the wrong company folio"}`. The bill must be a company checkout with zero net collections and zero applied advance credit. On tenants with night-audit upgrade 012, the API checks for a closed business date from the first billed room night through the later of the last billed room night and the checkout date.

HTTP 201 returns `voidId`, `checkoutId`, `requestId`, `voidedAmount`, `reason`, `userCode`, and `voidedAtUtc`. An exact retry returns the saved void with HTTP 200. HTTP 400 covers invalid input, and HTTP 401 indicates missing or invalid authentication. HTTP 403 indicates missing property membership or the void permission. HTTP 404 means the ID does not identify a company checkout in the caller's property and branch. HTTP 409 covers an existing void, active collections, applied advances, a closed audit, or a reused UUID with changed details.

Posted bill detail and history return `void: null` until a bill is voided. After HTTP 201 or an exact HTTP 200 retry, refresh the posted bill and company balance. The bill includes a `void` object with the same fields as the void response. PDF and Excel mark it as voided. Company balance and posted sales figures exclude the charge, and further receipt posting returns HTTP 409. The room stays checked out, and prior receipt history remains available. Read the checkout detail to get the current void status after a retry of the original checkout.

### NightAudit

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `POST` | `/api/NightAudit/RunNightAudit` | RunNightAuditRequest |
| `GET` | `/api/NightAudit/GetNightAuditStatus` | propertyCode and businessDate (query, required) |
| `GET` | `/api/NightAudit/GetNightAuditReport` | propertyCode and businessDate (query, required) |
| `GET` | `/api/NightAudit/GetNightAuditHistory` | propertyCode, fromDate, and toDate (query, required) |

Apply [012-HMS-NightAudit.sql](../DataBase/012-HMS-NightAudit.sql) and grant the `NIGHT_AUDIT` operation permission. The JWT supplies the branch, user, and role. For POST, send `propertyCode` and `businessDate` in the JSON body. Use `YYYY-MM-DD` in the body and queries.

The first room revenue close is for yesterday in Indian Standard Time. After the first close, each run closes the next consecutive completed date. The status returns `isClosed`, `nightAuditId`, `expectedBusinessDate`, `latestCompletedDate`, and `canRun` in `data`. `canRun` reflects the date sequence. The write checks stay eligibility and saved pricing before it commits.

HTTP 201 saves one report per property, branch, and business date. Repeating that date returns HTTP 200 with the saved report. HTTP 409 covers an out-of-sequence date, overdue or unmatched rooms, or unsupported or invalid pricing. Correct the reported condition and retry the same date. HTTP 404 on the report route means the date has no successful close.

Each report contains the close time in UTC, the operator, totals, and `roomNights`. It records the saved tax-exclusive rate less discount for supported direct-pay EP overnight stays and uses posted bill lines for completed stays. Complimentary rows have zero revenue. The report uses room-move history to attribute a room moved after midnight to its prior room. A row with `checkoutId` came from a saved bill. Night audit records room revenue before tax. Full settlement close, business-date controls for other transactions, and fiscal reports are pending.

The history route accepts an inclusive `YYYY-MM-DD` range of up to 366 days. HTTP 200 returns closed dates in descending business-date order with the audit ID, close time, operator, room-night counts, tariff, discount, and revenue before tax. Empty ranges return `data: []`. Choose a closed date to fetch the detailed report or download it using the Reports module.

### FinancialYear

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `GET` | `/api/FinancialYear/GetFinancialYearStatus` | propertyCode (query, required) |
| `POST` | `/api/FinancialYear/Rollover` | RolloverFinancialYearRequest |

Apply [013-HMS-FinancialYearRollover.sql](../DataBase/013-HMS-FinancialYearRollover.sql) and grant `FINANCIAL_YEAR_ROLLOVER`. The JWT supplies the branch, user, and role. A user-specific grant or denial takes precedence over the role. The upgrade requires at most one active financial year per property and branch.

Read status first. HTTP 200 returns `activePeriod` with `finId`, `fromDate`, `toDate`, and `finCode`, along with `canRollover`, `earliestRolloverDate`, and `blockingReason`. The first eligible day is April 1 in hotel local time after the active March 31 end date. A preexisting year that overlaps the next period or uses its code requires reconciliation.

To roll over, send `propertyCode`, `expectedFinId` from status, and a new UUID in `requestId`. HTTP 201 returns the `rolloverId`, `requestId`, `closedPeriod`, `newPeriod`, `rolledOverAtUtc`, and `userCode`. An identical retry returns HTTP 200. HTTP 409 covers a stale active period, mismatched reuse of a request ID, an unexpired or inconsistent current period, or a conflict with the next period. HTTP 404 means an active period is missing and HTTP 403 means the grant is missing.

Rollover keeps the previous period and opens the next April-to-March period in a single transaction. The new year code prefixes new check-in, GRC, driver, and reservation numbers. Existing records and backup markers are retained. The Financial Master list returns the active row first, and the legacy Financial Master write routes reject editing or deleting years managed by this workflow. The rollover route does not trigger a database backup. Fiscal bill numbering and full settlement close remain open.

### Dashboard

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `GET` | `/api/Dashboard/GetRoomStatusDashboard` | propertyCode (query, required, up to 5 characters) |
| `GET` | `/api/Dashboard/GetAdvanceCollectionsSummary` | propertyCode, fromDate, and toDate (query, required) |
| `GET` | `/api/Dashboard/GetPostedSalesSummary` | propertyCode, fromDate, and toDate (query, required) |
| `GET` | `/api/Dashboard/GetScheduledRoomMovements` | propertyCode and businessDate (query, required) |

Send a bearer token. The server uses its branch claim and the requested property to count active primary room records. HTTP 200 returns `totalRooms`, `occupiedRooms`, `vacantRooms`, `occupancyPercent`, and `statusCounts` in `data`. Each status row contains `statusCode` and `roomCount`. The backend counts `O` and `F` as occupied and `V` as vacant. Occupancy is occupied rooms divided by all active primary rooms, expressed as a percentage. An empty inventory returns zero totals and an empty `statusCounts` array.

For scheduled movements, send `businessDate` as `YYYY-MM-DD`. HTTP 200 returns `businessDate`, `arrivals`, and `departures` in `data`. Arrival rows contain `reservationNo`, `roomCode`, and `roomCount` for confirmed, unconverted inventory. Departure rows contain `checkInNo` and `roomNo` for occupied rooms due out on the selected date. Lists are empty when no rows qualify. A missing date returns HTTP 400.

Posted sales requires upgrade 011 and the Guest Check-Out permission. Send inclusive `YYYY-MM-DD` dates for up to 366 hotel-local checkout days. HTTP 200 returns `totals` and `days`, including dates with zero sales. Each day has `checkoutDate` and `amounts` with the same fields as `totals`. `roomRevenue` is room tariff after discount and before room tax. `roomTax` is saved room tax, and `otherCharges` includes tax on non-room charges. `grossBilled` is the sum before advance credit and rounding. `amountReceived` is the payment recorded at checkout. The response also provides `checkoutCount`, `advanceCredit`, and `roundingAdjustment`. This report groups saved checkouts by their checkout date. Night audit revenue and advance collections use separate workflows.

### Reports

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `GET` | `/api/Reports/GetReportList` | None |
| `GET` | `/api/Reports/GetHouseStatusReport` | propertyCode (query, required) |
| `GET` | `/api/Reports/GetCurrentOccupancyReport` | propertyCode (query, required) |
| `GET` | `/api/Reports/GetOccupancyForecastReport` | propertyCode, fromDate, and toDate (query, required) |
| `GET` | `/api/Reports/GetArrivalsDeparturesReport` | propertyCode and businessDate (query, required) |
| `GET` | `/api/Reports/GetInHouseGuestReport` | propertyCode (query, required) |
| `GET` | `/api/Reports/GetReservationReport` | propertyCode, fromDate, and toDate (query, required) |
| `GET` | `/api/Reports/GetCompanySalesReport` | propertyCode, fromDate, and toDate (query, required), companyCode (query, optional) |
| `GET` | `/api/Reports/GetPostedGstReconciliation` | propertyCode, fromDate, and toDate (query, required) |
| `GET` | `/api/Reports/ExportReportExcel/{reportId}` | reportId (path), propertyCode (query, required), businessDate or fromDate and toDate (as required by the report), companyCode (optional for company-sales) |
| `GET` | `/api/Reports/ExportReportPdf/{reportId}` | reportId (path), propertyCode (query, required), businessDate or fromDate and toDate (as required by the report), companyCode (optional for company-sales) |

These routes require a bearer token. Use the report list to get each report's `reportId`, display `name`, JSON `route`, `excelRoute`, `pdfRoute`, and date requirements. Report data uses the authenticated branch and a property code of up to five characters.

- House status returns `data.rooms` with `floorCode`, `roomNo`, `roomCode`, and `statusCode` per active primary room.
- Current occupancy returns the same fields and occupancy calculation as `GetRoomStatusDashboard`. It reflects current room status.
- Occupancy forecast uses report ID `occupancy-forecast`. Send inclusive `YYYY-MM-DD` dates starting today in Indian Standard Time, for up to 366 days. Each row contains `businessDate`, `roomCode`, `totalRooms`, `outOfServiceRooms`, `sellableRooms`, `occupiedRooms`, `reservedRooms`, `availableRooms`, `overbookedRooms`, and `projectedOccupancyPercent`. Active primary room inventory supplies capacity. Rooms currently blocked or under maintenance are out of service for the forecast. Demand includes active stays and confirmed unconverted reservations. The departure date releases capacity, with one day counted for a same-day booking or stay. Projected occupancy uses sellable rooms as the denominator and is null when sellable capacity is zero.
- Advance collections uses report ID `advance-collections` and the dashboard JSON route `GetAdvanceCollectionsSummary`. Send inclusive `YYYY-MM-DD` dates for up to 366 days. The result contains `receiptCount`, `grossAdvanceCollected`, `refundCount`, `advanceRefunded`, and `netAdvanceCollected` for the range and for each date in `days`. Receipts use their recorded transaction date, and refunds use their posting date. Net collections can be negative on refund-only days. Advance transfers preserve the original receipt and leave collections unchanged. The report uses the [advance refund schema](../DataBase/006-HMS-AdvanceRefunds.sql).
- Posted daily sales uses report ID `posted-daily-sales` with the same dates and permission as the dashboard JSON route `GetPostedSalesSummary`. The Excel workbook and PDF contain range totals and daily figures from the same saved checkout data. `companyChargedAmount` tracks amounts billed to companies by checkout date. `amountReceived` tracks payments collected at checkout. Use company receipt history for later collections.
- Night audit room revenue uses report ID `night-audit` and the JSON route `GetNightAuditReport`. Send `propertyCode` and a closed `businessDate` to the Excel or PDF export route. Both downloads include the saved close summary and room-night lines. HTTP 403 indicates missing `NIGHT_AUDIT` permission and HTTP 404 indicates the date has no successful close.
- Scheduled arrivals and departures takes a `YYYY-MM-DD` business date and returns the same `businessDate`, `arrivals`, and `departures` payload as `GetScheduledRoomMovements`.
- Guests in house returns one row per active occupied room stay in `data`, with `checkInNo`, `roomNo`, `guestCode`, `guestName`, `arrivalDate`, and `departureDate`. Older stays can have no matching guest name.
- The reservation report returns one row per reservation detail in `data`, with `reservationNo`, `guestCode`, `roomCode`, `arrivalDate`, `departureDate`, `roomCount`, and `isCancelled`. Both `YYYY-MM-DD` dates are inclusive and filter on arrival. A reversed range returns HTTP 400.
- Excel and PDF exports use the same query inputs and data as their JSON reports. HTTP 200 sends an `.xlsx` or `.pdf` attachment. Read it as a blob or stream. A missing or reversed required date returns HTTP 400, and an unknown report ID returns HTTP 404.

#### Company sales

Send inclusive charge dates in `YYYY-MM-DD` format for up to 366 days. For example, call `GET /api/Reports/GetCompanySalesReport?propertyCode=ABCH1&fromDate=2026-11-01&toDate=2026-11-30&companyCode=CO-001`. Omit the optional `companyCode` to include all companies. The code accepts up to 50 characters.

The response `data` contains `fromDate`, `toDate`, `companyCode`, `totals`, and `companies`. Each company row has `companyCode`, `companyName`, and `amounts`. The `totals` and each row's `amounts` specify `stayCount`, `roomNights`, `roomRevenue`, and `roomTax`. Amounts are in INR. A stay with multiple qualifying room nights counts once. The company name comes from the most recent qualifying checkout for that company code. A filter with no matching sales returns HTTP 200, zero totals, and an empty `companies` array.

Room nights come from positive, non-complimentary room charges in posted company checkout bills. The report groups by each saved charge date and subtracts the saved room discount from the tariff. It excludes voided bills, unposted stays, legacy night-audit-only data, and non-room charges. Advance credits and company receipt collections leave room revenue unchanged.

Use `company-sales` with the generic Excel and PDF routes and pass the same dates and company filter. All three formats require `GUEST_CHECKOUT` and active membership in the property and authenticated branch. HTTP 400 covers invalid inputs, HTTP 401 covers authentication, and HTTP 403 covers property access or the missing operation grant.

#### Posted GST reconciliation

Use `GET /api/Reports/GetPostedGstReconciliation?propertyCode=ABCH1&fromDate=2026-11-01&toDate=2026-11-30`. Send inclusive checkout dates in `YYYY-MM-DD` format for up to 31 days. Use report ID `posted-gst-reconciliation` and the same query for Excel and PDF. All three formats require `GUEST_CHECKOUT` and active membership in the requested property and authenticated branch.

The response `data` includes `fromDate`, `toDate`, `billCount`, `unclassifiedBillCount`, `totals`, and `bills`. Each bill has `checkoutId`, `checkInNo`, `checkoutDate`, and `amounts`. Totals and bill amounts include `billedBeforeTax`, `grossBilled`, `cgst`, `sgst`, `igst`, `utgst`, `unclassifiedTax`, and `totalTax` in INR. The gross comes from the posted checkout before advances, settlement and rounding. `billedBeforeTax` equals gross billed minus total tax. A range without bills returns HTTP 200, zero totals, and an empty list. Voided company bills are excluded.

Amounts come from saved snapshots. Room charge lines in checkout previews and newly posted bills include `taxComponents` with `taxDescriptionCode`, `taxDescriptionName`, `ratePercent`, and `amount`. Historical room taxes without components, check-in charge taxes, and taxes without an unambiguous saved GST label contribute to `unclassifiedTax`. A label goes into a GST column only when the saved components reconcile to the saved total and identify one GST type per component. Use `unclassifiedBillCount` to identify ranges needing review and each bill's `unclassifiedTax` to find the affected bills.

The report supports internal reconciliation. Statutory GSTR-1 export remains pending and requires filing data such as invoice identifiers, recipient GSTIN, place of supply, and HSN/SAC from a verified invoice source. [GST Portal GSTR-1 guide](https://tutorial.gst.gov.in/userguide/returns/Creation_of_Outward_Supplies_Return_in_GSTR-1.htm)

### Housekeeping

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `GET` | `/api/Housekeeping/GetRoomStatusGrid` | propertyCode (query, required) |
| `POST` | `/api/Housekeeping/MarkRoomClean` | MarkRoomCleanRequest |
| `POST` | `/api/Housekeeping/UpdateRoomStatus` | UpdateHousekeepingRoomStatusRequest |
| `GET` | `/api/Housekeeping/GetLostAndFoundList` | propertyCode (query, required), foundDate, returned, search (query, optional) |
| `POST` | `/api/Housekeeping/CreateLostAndFoundDetail` | CreateLostAndFoundRequest |
| `POST` | `/api/Housekeeping/ReturnLostAndFoundItem` | ReturnLostAndFoundRequest |
| `GET` | `/api/Housekeeping/GetHousekeepingItemList` | propertyCode (query, required) |
| `GET` | `/api/Housekeeping/GetHousekeepingChargeList` | propertyCode and checkInNo (query, required) |
| `POST` | `/api/Housekeeping/PostHousekeepingCharge` | PostHousekeepingChargeRequest |

The grid lists active primary rooms with `roomDetailId`, `floorCode`, `roomNo`, `roomCode`, `statusCode`, `canMarkClean`, and `canMarkDirty`. Use those flags to enable the actions. The server uses the branch and user from the bearer token and verifies active membership in the property and branch for status changes.

Send `propertyCode` and a positive `roomDetailId` to `MarkRoomClean` to move a dirty room (`D`) with no current stay to vacant (`V`). With `UpdateRoomStatus`, also send the grid's current status as `expectedStatusCode` and the new status as `statusCode`. Use `V` → `D` to put an unassigned vacant room back in the cleaning queue or `D` → `V` to mark it clean.

```json
{
  "propertyCode": "ABCH1",
  "roomDetailId": 123,
  "expectedStatusCode": "V",
  "statusCode": "D"
}
```

Both actions return HTTP 200 with `data.roomDetailId` and `data.statusCode`, HTTP 403 for missing active property membership, HTTP 404 for a room outside the active inventory in that property and branch, and HTTP 409 when the room is assigned to a stay or its status has changed. Refresh the grid after HTTP 409.

Lost and found requires the tenant upgrade [002-HMS-LostAndFound.sql](../DataBase/002-HMS-LostAndFound.sql). Send dates as `YYYY-MM-DD`.

- List returns rows in `data`, newest found date first. Use `returned=false` for items awaiting return, `returned=true` for returned items, or omit it for both. `search` matches substrings of the item name or area.
- Create takes `propertyCode`, `foundDate`, `itemName`, `area`, `foundBy`, and optional `guestRemark`. HTTP 201 returns `data.lostAndFoundId`.
- Return takes `propertyCode`, `lostAndFoundId`, `returnedDate`, `returnedBy`, and optional `returnRemark`. HTTP 200 records the return. HTTP 400 rejects a date before the found date, HTTP 404 indicates the item is absent from the selected tenant, and HTTP 409 indicates it was already returned.

The housekeeping item catalog returns active items linked to active housekeeping revenue heads. Charge posting and history require [004-HMS-FolioCharges.sql](../DataBase/004-HMS-FolioCharges.sql).

- Post takes `propertyCode`, `checkInNo`, `roomDetailId`, `itemId`, an integer `quantity` from 1 to 9999, and a UUID `requestId`. The room must still be occupied by the specified stay. The server records the current item price and tax code and returns `chargeId`, `unitPrice`, and the pre-tax `subtotal`.
- HTTP 201 means a charge was posted. Retry the same request ID and details to receive the original charge with HTTP 200. An unavailable item returns HTTP 400, a room or stay mismatch returns HTTP 404, and reusing the request ID with different details returns HTTP 409.
- The charge list returns posted lines for the check-in, newest first. An unmatched check-in returns an empty array. Use the stay folio preview to see estimated tax. Final checkout integration is pending.

### Advances

| Method | Route | Request model or parameters |
| --- | --- | --- |
| `GET` | `/api/Advance/GetAdvanceList` | propertyCode and exactly one of reservationNo or checkInNo (query) |
| `GET` | `/api/Advance/GetAdvanceReceiptSummary` | propertyCode, fromDate, and toDate (query, required) |
| `POST` | `/api/Advance/CreateAdvanceDetail` | CreateAdvanceRequest |
| `POST` | `/api/Advance/AllocateReservationAdvance` | AllocateReservationAdvanceRequest |
| `GET` | `/api/Advance/GetAdvanceRefundList` | propertyCode and advanceReceiptId (query, required) |
| `POST` | `/api/Advance/RefundAdvanceDetail` | RefundAdvanceRequest |
| `POST` | `/api/Advance/TransferStayAdvance` | TransferStayAdvanceRequest |
| `GET` | `/api/Advance/GetAdvanceTransferHistory` | propertyCode and advanceReceiptId (query, required) |

The routes use the branch from the bearer token. The list returns recorded receipts newest first, with receipt identifiers, reservation and check-in references, payment modes, transaction date, `amountPaid`, and the stored `amountBalance`. An unmatched reference returns an empty array, and supplying both or neither reference returns HTTP 400.

The summary takes inclusive dates in `YYYY-MM-DD` format and returns `receiptCount`, `amountPaid`, and totals by main payment mode. It reports gross advance receipts by transaction date.

Recording requires [003-HMS-AdvanceRecording.sql](../DataBase/003-HMS-AdvanceRecording.sql). Send `propertyCode`, exactly one of `reservationNo` or `checkInNo`, an active `mainModeId`, `subModeId` if applicable (use 0 or omit it otherwise), a positive `amountPaid`, the current `amountBalance` snapshot, and a unique UUID `requestId`. Both amounts accept at most two decimal places. Receipt recording does not process a payment with a gateway.

HTTP 201 returns `data.advanceReceiptId` and `data.receiptNo`. Retry with the same request ID and details to receive the original receipt with HTTP 200. Reusing the ID for different details returns HTTP 409. An unavailable payment mode returns HTTP 400, and a missing or ineligible reservation or stay returns HTTP 404.

Allocation requires [005-HMS-AdvanceAllocation.sql](../DataBase/005-HMS-AdvanceAllocation.sql). Send `propertyCode`, `advanceReceiptId`, and `checkInNo`. The full positive receipt amount can be assigned once to an active stay on the same uncancelled reservation. HTTP 201 returns `data.advanceReceiptId`, `data.checkInNo`, and `data.amountApplied`. Retrying the same assignment returns HTTP 200. HTTP 404 indicates the receipt is outside the selected tenant or absent. HTTP 409 indicates the receipt is ineligible or assigned to a different stay. Receipt history and payment summaries continue to report the original receipt. Use the folio preview to see the allocation.

Refunds require [006-HMS-AdvanceRefunds.sql](../DataBase/006-HMS-AdvanceRefunds.sql). Send `propertyCode`, `advanceReceiptId`, a positive `amount` with at most two decimal places, `reason`, and a UUID `requestId`. This records a refund already handled by staff. Reservation-linked advances use the separate cancellation workflow. This endpoint accepts advances posted with `CreateAdvanceDetail` directly to an active walk-in stay.

HTTP 201 returns the refund ID, receipt ID, and amount. An identical retry returns HTTP 200. HTTP 404 indicates the receipt is absent from the selected tenant. HTTP 409 indicates ineligibility, insufficient remaining funds, or request-ID reuse with different details. The refund list returns recorded rows newest first or an empty array.

Advance transfers require [010-HMS-AdvanceTransfers.sql](../DataBase/010-HMS-AdvanceTransfers.sql) and an active user in the selected property and JWT branch. Both check-ins must have active rooms within that tenant. Select a positive, unrefunded receipt posted directly to a stay. The workflow moves the full credit, so the request has no amount field. Reservation-linked receipts use the allocation workflow. Refunds through `RefundAdvanceDetail` are unavailable for transferred receipts.

```json
{
  "propertyCode": "ABCH1",
  "advanceReceiptId": 123,
  "sourceCheckInNo": "CI-000123",
  "destinationCheckInNo": "CI-000124",
  "requestId": "98f06dbc-80f4-49b7-beb8-fe9fd8776a28",
  "reason": "Guest requested the credit be moved to the other stay"
}
```

HTTP 201 returns `data.transferId`, `advanceReceiptId`, `requestId`, `sourceCheckInNo`, `destinationCheckInNo`, `amountTransferred`, `reason`, `transferredAt` (IST), and `userCode`. An identical retry returns the original transfer with HTTP 200. Missing inputs, an empty UUID, or matching check-in numbers return HTTP 400. HTTP 403 indicates the user is inactive or outside the property or branch. HTTP 404 indicates the receipt is outside the selected tenant or absent. HTTP 409 covers inactive stays, receipts that are ineligible or have moved from the requested source, and a UUID reused with different details.

Transfer history returns the same entries, newest first, or an empty array. After a transfer, refresh both stay folios and their `GetAdvanceList` lookups by check-in number. The destination shows the credit under the original receipt ID. A subsequent transfer uses the current destination as its source and a new UUID. Receipt summaries continue to report the original payment at its original transaction date.

## HMS workflows pending APIs

Separate invoice splitting, full settlement close, statutory GST return export, and web-based database backup administration remain open. The existing Checkout API supports split payment tenders for a single invoice. Database backup and restore are currently SQL Server operations.
