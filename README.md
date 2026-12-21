# @winthrop-intelligence/winthrop-client-typescript@1.55.31

A TypeScript SDK client for the api-gateway.default.svc.cluster.local API.

## Usage

First, install the SDK from npm.

```bash
npm install @winthrop-intelligence/winthrop-client-typescript --save
```

Next, try it out.


```ts
import {
  Configuration,
  ContractsApi,
} from '@winthrop-intelligence/winthrop-client-typescript';
import type { CreateContractDirectUploadOperationRequest } from '@winthrop-intelligence/winthrop-client-typescript';

async function example() {
  console.log("🚀 Testing @winthrop-intelligence/winthrop-client-typescript SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: ApiKey
    apiKey: "YOUR API KEY",
    // To configure OAuth2 access token for authorization: Oauth2 application
    accessToken: "YOUR ACCESS TOKEN",
  });
  const api = new ContractsApi(config);

  const body = {
    // CreateContractDirectUploadRequest
    createContractDirectUploadRequest: ...,
  } satisfies CreateContractDirectUploadOperationRequest;

  try {
    const data = await api.createContractDirectUpload(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```


## Documentation

### API Endpoints

All URIs are relative to *http://api-gateway.default.svc.cluster.local*

| Class | Method | HTTP request | Description
| ----- | ------ | ------------ | -------------
*ContractsApi* | [**createContractDirectUpload**](docs/ContractsApi.md#createcontractdirectuploadoperation) | **POST** /api/v1/contracts/direct_uploads | 
*ContractsApi* | [**createPendingContract**](docs/ContractsApi.md#creatependingcontract) | **POST** /api/v1/contracts | 
*ContractsApi* | [**deletePendingContract**](docs/ContractsApi.md#deletependingcontract) | **DELETE** /api/v1/contracts/{contractId} | 
*ContractsApi* | [**getCompensationVerificationStatus**](docs/ContractsApi.md#getcompensationverificationstatus) | **GET** /api/v1/compensation_verification_status | Verification status of every compensation row of some schools in one season
*ContractsApi* | [**getCompensationVerificationStatusCounts**](docs/ContractsApi.md#getcompensationverificationstatuscounts) | **GET** /api/v1/compensation_verification_status/counts | Verification status counts for some schools in one season, no rows
*ContractsApi* | [**getContractHistory**](docs/ContractsApi.md#getcontracthistory) | **GET** /api/v1/contract_history | 
*ContractsApi* | [**listContractVerifications**](docs/ContractsApi.md#listcontractverifications) | **GET** /api/v1/contract_verifications | List verification events across contracts
*ContractsApi* | [**publishPendingContract**](docs/ContractsApi.md#publishpendingcontractoperation) | **POST** /api/v1/contracts/{contractId}/publish | 
*ContractsApi* | [**replaceContractFile**](docs/ContractsApi.md#replacecontractfile) | **PUT** /api/v1/contracts/{contractId}/file | 
*ContractsApi* | [**swapContractRawContracts**](docs/ContractsApi.md#swapcontractrawcontractsoperation) | **POST** /api/v1/contracts/swap_raw_contracts | 
*ContractsApi* | [**updateContract**](docs/ContractsApi.md#updatecontractoperation) | **PATCH** /api/v1/contracts/{contractId} | 
*CtbApi* | [**applyCtbCompensation**](docs/CtbApi.md#applyctbcompensation) | **POST** /api/v1/ctb_compensation_apply | 
*DealsApi* | [**createPendingDeal**](docs/DealsApi.md#creatependingdeal) | **POST** /api/v1/deals | 
*DealsApi* | [**deletePendingDeal**](docs/DealsApi.md#deletependingdeal) | **DELETE** /api/v1/deals/{dealId} | 
*DealsApi* | [**publishPendingDeal**](docs/DealsApi.md#publishpendingdealoperation) | **POST** /api/v1/deals/{dealId}/publish | 
*DefaultApi* | [**archiveAdminFoiaLabels**](docs/DefaultApi.md#archiveadminfoialabels) | **POST** /api/v1/admin/foia_labels/{id}/archive | 
*DefaultApi* | [**attachIncomeReportFile**](docs/DefaultApi.md#attachincomereportfile) | **POST** /api/v1/income_reports/{incomeReportId}/attach_file | 
*DefaultApi* | [**averageConferenceComp**](docs/DefaultApi.md#averageconferencecomp) | **GET** /api/v1/compensations/average_conference_comp | 
*DefaultApi* | [**averageDivisionComp**](docs/DefaultApi.md#averagedivisioncomp) | **GET** /api/v1/compensations/average_division_comp | 
*DefaultApi* | [**averageSchoolComp**](docs/DefaultApi.md#averageschoolcomp) | **GET** /api/v1/compensations/average_school_comp | 
*DefaultApi* | [**averageSubdivisionComp**](docs/DefaultApi.md#averagesubdivisioncomp) | **GET** /api/v1/compensations/average_subdivision_comp | 
*DefaultApi* | [**batchGuaranteeEconomics**](docs/DefaultApi.md#batchguaranteeeconomicsoperation) | **POST** /api/v1/guarantee_economics/batch | 
*DefaultApi* | [**bulkCreateGamePostSearches**](docs/DefaultApi.md#bulkcreategamepostsearchesoperation) | **POST** /api/v1/game_post_searches/bulk_create | 
*DefaultApi* | [**bulkCreateGames**](docs/DefaultApi.md#bulkcreategamesoperation) | **POST** /api/v1/games/bulk | 
*DefaultApi* | [**bulkUpdateAdminContractRequestSearches**](docs/DefaultApi.md#bulkupdateadmincontractrequestsearchesoperation) | **POST** /api/v1/admin/contract_request_searches/bulk_update | 
*DefaultApi* | [**bulkUpdateAdminSeasonStatsEditor**](docs/DefaultApi.md#bulkupdateadminseasonstatseditoroperation) | **PATCH** /api/v1/admin/season_stats_editor/bulk_update | 
*DefaultApi* | [**bulkUpdateGamePostSearches**](docs/DefaultApi.md#bulkupdategamepostsearchesoperation) | **POST** /api/v1/game_post_searches/bulk_update | 
*DefaultApi* | [**cancelAdminArchiveTransferRequest**](docs/DefaultApi.md#canceladminarchivetransferrequest) | **DELETE** /api/v1/admin/archive_transfer_requests/{id} | 
*DefaultApi* | [**closeCompensationRequestedItem**](docs/DefaultApi.md#closecompensationrequesteditem) | **POST** /api/v1/requested_items/{requestedItemId}/compensation_closure | 
*DefaultApi* | [**compareColi**](docs/DefaultApi.md#comparecoli) | **GET** /api/v1/schools/compare_coli | 
*DefaultApi* | [**confirmEmailAdminUser**](docs/DefaultApi.md#confirmemailadminuser) | **POST** /api/v1/admin/users/{id}/confirm_email | 
*DefaultApi* | [**copyAdminCompensationToNextYear**](docs/DefaultApi.md#copyadmincompensationtonextyear) | **POST** /api/v1/admin/compensations/{id}/copy_to_next_year | 
*DefaultApi* | [**copyForYearAdminPositions**](docs/DefaultApi.md#copyforyearadminpositions) | **POST** /api/v1/admin/positions/copy_for_year | 
*DefaultApi* | [**copyToNextYearAdminPosition**](docs/DefaultApi.md#copytonextyearadminposition) | **POST** /api/v1/admin/positions/{id}/copy_to_next_year | 
*DefaultApi* | [**createAccountUser**](docs/DefaultApi.md#createaccountuseroperation) | **POST** /api/v1/account_users | 
*DefaultApi* | [**createAdminArchiveTransferRequest**](docs/DefaultApi.md#createadminarchivetransferrequest) | **POST** /api/v1/admin/archive_transfer_requests | 
*DefaultApi* | [**createAdminCoach**](docs/DefaultApi.md#createadmincoachoperation) | **POST** /api/v1/admin/coaches | 
*DefaultApi* | [**createAdminCoachAprUpload**](docs/DefaultApi.md#createadmincoachaprupload) | **POST** /api/v1/admin/coaches/coach_apr_upload | 
*DefaultApi* | [**createAdminCoachContract**](docs/DefaultApi.md#createadmincoachcontract) | **POST** /api/v1/admin/coach_contracts | 
*DefaultApi* | [**createAdminCoachContractsOutsideIncome**](docs/DefaultApi.md#createadmincoachcontractsoutsideincome) | **POST** /api/v1/admin/coach_contracts/outside_income_upload | 
*DefaultApi* | [**createAdminCoachMassUpdate**](docs/DefaultApi.md#createadmincoachmassupdate) | **POST** /api/v1/admin/coaches/mass_update | 
*DefaultApi* | [**createAdminCoachMergeLog**](docs/DefaultApi.md#createadmincoachmergelogoperation) | **POST** /api/v1/admin/coach_merge_logs | 
*DefaultApi* | [**createAdminCoachProfileMatch**](docs/DefaultApi.md#createadmincoachprofilematch) | **POST** /api/v1/admin/coaches/profile_match | 
*DefaultApi* | [**createAdminCoachUpload**](docs/DefaultApi.md#createadmincoachupload) | **POST** /api/v1/admin/coaches/upload | 
*DefaultApi* | [**createAdminConferences**](docs/DefaultApi.md#createadminconferencesoperation) | **POST** /api/v1/admin/conferences | 
*DefaultApi* | [**createAdminConferenceships**](docs/DefaultApi.md#createadminconferenceshipsoperation) | **POST** /api/v1/admin/conferenceships | 
*DefaultApi* | [**createAdminContact**](docs/DefaultApi.md#createadmincontact) | **POST** /api/v1/admin/contacts | 
*DefaultApi* | [**createAdminContract**](docs/DefaultApi.md#createadmincontract) | **POST** /api/v1/admin/contracts | 
*DefaultApi* | [**createAdminDeal**](docs/DefaultApi.md#createadmindealoperation) | **POST** /api/v1/admin/deals | 
*DefaultApi* | [**createAdminDealStatuses**](docs/DefaultApi.md#createadmindealstatusesoperation) | **POST** /api/v1/admin/deal_statuses | 
*DefaultApi* | [**createAdminDeskReport**](docs/DefaultApi.md#createadmindeskreport) | **POST** /api/v1/admin/desk_reports | 
*DefaultApi* | [**createAdminDeskReportArtifact**](docs/DefaultApi.md#createadmindeskreportartifact) | **POST** /api/v1/admin/desk_reports/{desk_report_uuid}/artifacts | 
*DefaultApi* | [**createAdminDeskReportCoverImage**](docs/DefaultApi.md#createadmindeskreportcoverimage) | **POST** /api/v1/admin/desk_reports/{desk_report_uuid}/cover_images | 
*DefaultApi* | [**createAdminFoiaContacts**](docs/DefaultApi.md#createadminfoiacontacts) | **POST** /api/v1/admin/foia_contacts | 
*DefaultApi* | [**createAdminFoiaLabels**](docs/DefaultApi.md#createadminfoialabels) | **POST** /api/v1/admin/foia_labels | 
*DefaultApi* | [**createAdminFoiaRequestBuilder**](docs/DefaultApi.md#createadminfoiarequestbuilder) | **POST** /api/v1/admin/foia_request_builder | 
*DefaultApi* | [**createAdminFoiaRequestBulkQuickActions**](docs/DefaultApi.md#createadminfoiarequestbulkquickactionsoperation) | **POST** /api/v1/admin/foia_requests/{id}/bulk_quick_actions | 
*DefaultApi* | [**createAdminFoiaRequests**](docs/DefaultApi.md#createadminfoiarequests) | **POST** /api/v1/admin/foia_requests | 
*DefaultApi* | [**createAdminGameContractsUploader**](docs/DefaultApi.md#createadmingamecontractsuploader) | **POST** /api/v1/admin/game_contracts_uploader | 
*DefaultApi* | [**createAdminGamesMassUpdate**](docs/DefaultApi.md#createadmingamesmassupdate) | **POST** /api/v1/admin/games/mass_update | 
*DefaultApi* | [**createAdminGamesUpload**](docs/DefaultApi.md#createadmingamesupload) | **POST** /api/v1/admin/games/upload | 
*DefaultApi* | [**createAdminImpersonations**](docs/DefaultApi.md#createadminimpersonationsoperation) | **POST** /api/v1/admin/impersonations | 
*DefaultApi* | [**createAdminIncomeReport**](docs/DefaultApi.md#createadminincomereport) | **POST** /api/v1/admin/income_reports | 
*DefaultApi* | [**createAdminInvoice**](docs/DefaultApi.md#createadmininvoice) | **POST** /api/v1/admin/invoices | 
*DefaultApi* | [**createAdminPlayer**](docs/DefaultApi.md#createadminplayer) | **POST** /api/v1/admin/players | 
*DefaultApi* | [**createAdminPlayerStats**](docs/DefaultApi.md#createadminplayerstats) | **POST** /api/v1/admin/player_stats | 
*DefaultApi* | [**createAdminPosition**](docs/DefaultApi.md#createadminpositionoperation) | **POST** /api/v1/admin/positions | 
*DefaultApi* | [**createAdminPositionTypes**](docs/DefaultApi.md#createadminpositiontypes) | **POST** /api/v1/admin/position_types | 
*DefaultApi* | [**createAdminRankingsUpload**](docs/DefaultApi.md#createadminrankingsupload) | **POST** /api/v1/admin/rankings/upload | 
*DefaultApi* | [**createAdminRequestedItemRiNote**](docs/DefaultApi.md#createadminrequesteditemrinote) | **POST** /api/v1/admin/requested_items/{requested_item_id}/ri_note | 
*DefaultApi* | [**createAdminSchoolDeal**](docs/DefaultApi.md#createadminschooldealoperation) | **POST** /api/v1/admin/schools/{school_id}/deals | 
*DefaultApi* | [**createAdminSchoolGame**](docs/DefaultApi.md#createadminschoolgameoperation) | **POST** /api/v1/admin/schools/{school_id}/games | 
*DefaultApi* | [**createAdminSchoolNames**](docs/DefaultApi.md#createadminschoolnamesoperation) | **POST** /api/v1/admin/school_names | 
*DefaultApi* | [**createAdminSchoolRevenue**](docs/DefaultApi.md#createadminschoolrevenue) | **POST** /api/v1/admin/schools/{schoolId}/revenue | 
*DefaultApi* | [**createAdminSchoolRevenueCombinedUpload**](docs/DefaultApi.md#createadminschoolrevenuecombinedupload) | **POST** /api/v1/admin/schools/{schoolId}/revenue/combined_upload | 
*DefaultApi* | [**createAdminSchoolUpload**](docs/DefaultApi.md#createadminschoolupload) | **POST** /api/v1/admin/school_uploads | 
*DefaultApi* | [**createAdminSchools**](docs/DefaultApi.md#createadminschools) | **POST** /api/v1/admin/schools | 
*DefaultApi* | [**createAdminSeasonStatsImport**](docs/DefaultApi.md#createadminseasonstatsimport) | **POST** /api/v1/admin/season_stats_imports | 
*DefaultApi* | [**createAdminSport**](docs/DefaultApi.md#createadminsport) | **POST** /api/v1/admin/sports | 
*DefaultApi* | [**createAdminSubdivisionMembership**](docs/DefaultApi.md#createadminsubdivisionmembershipoperation) | **POST** /api/v1/admin/subdivision_memberships | 
*DefaultApi* | [**createAdminTerminationAgreement**](docs/DefaultApi.md#createadminterminationagreement) | **POST** /api/v1/admin/termination_agreements | 
*DefaultApi* | [**createAdminUser**](docs/DefaultApi.md#createadminuseroperation) | **POST** /api/v1/admin/users | 
*DefaultApi* | [**createAdminVendorDeal**](docs/DefaultApi.md#createadminvendordeal) | **POST** /api/v1/admin/vendors/{vendor_id}/deals | 
*DefaultApi* | [**createAdminVendors**](docs/DefaultApi.md#createadminvendorsoperation) | **POST** /api/v1/admin/vendors | 
*DefaultApi* | [**createAdminYoutubeVideo**](docs/DefaultApi.md#createadminyoutubevideo) | **POST** /api/v1/admin/youtube_videos | 
*DefaultApi* | [**createCashflow**](docs/DefaultApi.md#createcashflow) | **POST** /api/v1/cashflows | 
*DefaultApi* | [**createCoach**](docs/DefaultApi.md#createcoach) | **POST** /api/v1/coaches | 
*DefaultApi* | [**createCompensation**](docs/DefaultApi.md#createcompensationoperation) | **POST** /api/v1/compensations | 
*DefaultApi* | [**createConference**](docs/DefaultApi.md#createconference) | **POST** /api/v1/conferences | 
*DefaultApi* | [**createConferenceship**](docs/DefaultApi.md#createconferenceship) | **POST** /api/v1/conferenceships | 
*DefaultApi* | [**createContactSearch**](docs/DefaultApi.md#createcontactsearchoperation) | **POST** /api/v1/contact_searches | 
*DefaultApi* | [**createContractVerification**](docs/DefaultApi.md#createcontractverificationoperation) | **POST** /api/v1/raw_contracts/{raw_contractId}/verifications | Append a contract verification event
*DefaultApi* | [**createDealVerification**](docs/DefaultApi.md#createdealverificationoperation) | **POST** /api/v1/deals/{dealId}/verifications | Append a deal verification event
*DefaultApi* | [**createDeskReportArchive**](docs/DefaultApi.md#createdeskreportarchive) | **POST** /api/v1/desk_reports/{uuid}/archive | 
*DefaultApi* | [**createDeskReportOpened**](docs/DefaultApi.md#createdeskreportopened) | **POST** /api/v1/desk_reports/{uuid}/opened | 
*DefaultApi* | [**createDeskRequest**](docs/DefaultApi.md#createdeskrequestoperation) | **POST** /api/v1/desk_requests | 
*DefaultApi* | [**createFavorite**](docs/DefaultApi.md#createfavoriteoperation) | **POST** /api/v1/favorites | 
*DefaultApi* | [**createFavoritesCategory**](docs/DefaultApi.md#createfavoritescategoryoperation) | **POST** /api/v1/favorites_categories | 
*DefaultApi* | [**createFirstRequestedItemNote**](docs/DefaultApi.md#createfirstrequesteditemnoteoperation) | **POST** /api/v1/requested_items/{requestedItemId}/ri_note/create_if_blank | 
*DefaultApi* | [**createFoiaLabel**](docs/DefaultApi.md#createfoialabel) | **POST** /api/v1/foia_labels | 
*DefaultApi* | [**createFoiaRequest**](docs/DefaultApi.md#createfoiarequest) | **POST** /api/v1/foia_requests | 
*DefaultApi* | [**createFoiaRequestFollowupSentEvent**](docs/DefaultApi.md#createfoiarequestfollowupsentevent) | **POST** /api/v1/admin/foia_requests/{foiaRequestId}/followup_sent_events | Record a sent FOIA follow-up
*DefaultApi* | [**createFrsExport**](docs/DefaultApi.md#createfrsexportoperation) | **POST** /api/v1/frs_exports | 
*DefaultApi* | [**createGame**](docs/DefaultApi.md#creategameoperation) | **POST** /api/v1/games | 
*DefaultApi* | [**createGamePost**](docs/DefaultApi.md#creategamepost) | **POST** /api/v1/game_posts | 
*DefaultApi* | [**createGamePostSearch**](docs/DefaultApi.md#creategamepostsearchoperation) | **POST** /api/v1/game_post_searches | 
*DefaultApi* | [**createIncomeReport**](docs/DefaultApi.md#createincomereport) | **POST** /api/v1/income_reports | 
*DefaultApi* | [**createJobPost**](docs/DefaultApi.md#createjobpost) | **POST** /central_jobs/job_posts | Create a job post
*DefaultApi* | [**createMcpEvent**](docs/DefaultApi.md#createmcpeventoperation) | **POST** /api/v1/mcp_events | 
*DefaultApi* | [**createNote**](docs/DefaultApi.md#createnoteoperation) | **POST** /api/v1/notes | 
*DefaultApi* | [**createPageView**](docs/DefaultApi.md#createpageviewoperation) | **POST** /api/v1/page_views | 
*DefaultApi* | [**createPasswordReset**](docs/DefaultApi.md#createpasswordresetoperation) | **POST** /api/v1/password_reset | 
*DefaultApi* | [**createPosition**](docs/DefaultApi.md#createposition) | **POST** /api/v1/positions | 
*DefaultApi* | [**createRequestedItem**](docs/DefaultApi.md#createrequesteditem) | **POST** /api/v1/requested_items | 
*DefaultApi* | [**createRequestedItemRiNote**](docs/DefaultApi.md#createrequesteditemrinote) | **POST** /api/v1/requested_items/{requestedItemId}/ri_note | 
*DefaultApi* | [**createScheduleIntent**](docs/DefaultApi.md#createscheduleintentoperation) | **POST** /api/v1/schedule_intents | 
*DefaultApi* | [**createScheduleTournament**](docs/DefaultApi.md#createscheduletournamentoperation) | **POST** /api/v1/schedule_tournaments | 
*DefaultApi* | [**createSchedulingMessage**](docs/DefaultApi.md#createschedulingmessage) | **POST** /api/v1/scheduling_messages | 
*DefaultApi* | [**createSchoolGroup**](docs/DefaultApi.md#createschoolgroupoperation) | **POST** /api/v1/school_groups | 
*DefaultApi* | [**createSeason**](docs/DefaultApi.md#createseasonoperation) | **POST** /api/v1/seasons | 
*DefaultApi* | [**createSubscription**](docs/DefaultApi.md#createsubscription) | **POST** /api/v1/subscriptions | 
*DefaultApi* | [**createTeamScheduleFavorite**](docs/DefaultApi.md#createteamschedulefavoriteoperation) | **POST** /api/v1/team_schedule_favorites | 
*DefaultApi* | [**createUpload**](docs/DefaultApi.md#createupload) | **POST** /api/v1/uploads | 
*DefaultApi* | [**deleteAccountUser**](docs/DefaultApi.md#deleteaccountuser) | **DELETE** /api/v1/account_users/{accountUserId} | 
*DefaultApi* | [**deleteAdminDeskReportArtifact**](docs/DefaultApi.md#deleteadmindeskreportartifact) | **DELETE** /api/v1/admin/desk_reports/{desk_report_uuid}/artifacts/{id} | 
*DefaultApi* | [**deleteAdminDeskReportCoverImage**](docs/DefaultApi.md#deleteadmindeskreportcoverimage) | **DELETE** /api/v1/admin/desk_reports/{desk_report_uuid}/cover_images/{slot} | 
*DefaultApi* | [**deleteCashflow**](docs/DefaultApi.md#deletecashflow) | **DELETE** /api/v1/cashflows/{cashflowId} | 
*DefaultApi* | [**deleteCompensation**](docs/DefaultApi.md#deletecompensation) | **DELETE** /api/v1/compensations/{compensationId} | 
*DefaultApi* | [**deleteConference**](docs/DefaultApi.md#deleteconference) | **DELETE** /api/v1/conferences/{conferenceId} | 
*DefaultApi* | [**deleteConferenceship**](docs/DefaultApi.md#deleteconferenceship) | **DELETE** /api/v1/conferenceships/{conferenceshipId} | 
*DefaultApi* | [**deleteContactSearch**](docs/DefaultApi.md#deletecontactsearch) | **DELETE** /api/v1/contact_searches/{id} | 
*DefaultApi* | [**deleteDeskReportArchive**](docs/DefaultApi.md#deletedeskreportarchive) | **DELETE** /api/v1/desk_reports/{uuid}/archive | 
*DefaultApi* | [**deleteEarnedIncentive**](docs/DefaultApi.md#deleteearnedincentive) | **DELETE** /api/v1/earned_incentives/{earnedIncentiveId} | 
*DefaultApi* | [**deleteFavorite**](docs/DefaultApi.md#deletefavorite) | **DELETE** /api/v1/favorites/{id} | 
*DefaultApi* | [**deleteFavoritesCategory**](docs/DefaultApi.md#deletefavoritescategory) | **DELETE** /api/v1/favorites_categories/{id} | 
*DefaultApi* | [**deleteFoiaLabel**](docs/DefaultApi.md#deletefoialabel) | **DELETE** /api/v1/foia_labels/{foiaLabelId} | 
*DefaultApi* | [**deleteFoiaRequest**](docs/DefaultApi.md#deletefoiarequest) | **DELETE** /api/v1/foia_requests/{foiaRequestId} | 
*DefaultApi* | [**deleteGame**](docs/DefaultApi.md#deletegame) | **DELETE** /api/v1/games/{gameId} | 
*DefaultApi* | [**deleteGameContractRawContract**](docs/DefaultApi.md#deletegamecontractrawcontract) | **DELETE** /api/v1/game_contracts/{game_contractId}/delete_raw_contract | 
*DefaultApi* | [**deleteGamePost**](docs/DefaultApi.md#deletegamepost) | **DELETE** /api/v1/game_posts/{gamePostId} | 
*DefaultApi* | [**deleteGamePostSearch**](docs/DefaultApi.md#deletegamepostsearch) | **DELETE** /api/v1/game_post_searches/{gamePostSearchId} | 
*DefaultApi* | [**deleteIncomeReport**](docs/DefaultApi.md#deleteincomereport) | **DELETE** /api/v1/income_reports/{incomeReportId} | 
*DefaultApi* | [**deleteJobPost**](docs/DefaultApi.md#deletejobpost) | **DELETE** /central_jobs/job_posts/{jobPostId} | Delete a job post
*DefaultApi* | [**deleteNote**](docs/DefaultApi.md#deletenote) | **DELETE** /api/v1/notes/{id} | 
*DefaultApi* | [**deletePosition**](docs/DefaultApi.md#deleteposition) | **DELETE** /api/v1/positions/{positionId} | 
*DefaultApi* | [**deleteRawContract**](docs/DefaultApi.md#deleterawcontract) | **DELETE** /api/v1/raw_contracts/{raw_contractId} | 
*DefaultApi* | [**deleteRequestedItem**](docs/DefaultApi.md#deleterequesteditem) | **DELETE** /api/v1/requested_items/{requestedItemId} | 
*DefaultApi* | [**deleteScheduleIntent**](docs/DefaultApi.md#deletescheduleintent) | **DELETE** /api/v1/schedule_intents/{scheduleIntentId} | 
*DefaultApi* | [**deleteScheduleTournament**](docs/DefaultApi.md#deletescheduletournament) | **DELETE** /api/v1/schedule_tournaments/{scheduleTournamentId} | 
*DefaultApi* | [**deleteSchoolGroup**](docs/DefaultApi.md#deleteschoolgroup) | **DELETE** /api/v1/school_groups/{schoolGroupId} | 
*DefaultApi* | [**deleteSeason**](docs/DefaultApi.md#deleteseason) | **DELETE** /api/v1/seasons/{seasonId} | 
*DefaultApi* | [**deleteTeamScheduleFavorite**](docs/DefaultApi.md#deleteteamschedulefavorite) | **DELETE** /api/v1/team_schedule_favorites/{id} | 
*DefaultApi* | [**deleteTeamScheduleNote**](docs/DefaultApi.md#deleteteamschedulenote) | **DELETE** /api/v1/team_schedule_notes/{fil_team_id} | 
*DefaultApi* | [**deleteTeamSeasonResult**](docs/DefaultApi.md#deleteteamseasonresult) | **DELETE** /api/v1/team_season_results/{teamSeasonResultId} | 
*DefaultApi* | [**deleteUpload**](docs/DefaultApi.md#deleteupload) | **DELETE** /api/v1/uploads/{uploadId} | 
*DefaultApi* | [**destroyAdminAvatars**](docs/DefaultApi.md#destroyadminavatars) | **DELETE** /api/v1/admin/avatars/{id} | 
*DefaultApi* | [**destroyAdminCoach**](docs/DefaultApi.md#destroyadmincoach) | **DELETE** /api/v1/admin/coaches/{id} | 
*DefaultApi* | [**destroyAdminCompensation**](docs/DefaultApi.md#destroyadmincompensation) | **DELETE** /api/v1/admin/compensations/{id} | 
*DefaultApi* | [**destroyAdminConferences**](docs/DefaultApi.md#destroyadminconferences) | **DELETE** /api/v1/admin/conferences/{id} | 
*DefaultApi* | [**destroyAdminConferenceships**](docs/DefaultApi.md#destroyadminconferenceships) | **DELETE** /api/v1/admin/conferenceships/{id} | 
*DefaultApi* | [**destroyAdminContact**](docs/DefaultApi.md#destroyadmincontact) | **DELETE** /api/v1/admin/contacts/{id} | 
*DefaultApi* | [**destroyAdminContract**](docs/DefaultApi.md#destroyadmincontract) | **DELETE** /api/v1/admin/contracts/{id} | 
*DefaultApi* | [**destroyAdminDeal**](docs/DefaultApi.md#destroyadmindeal) | **DELETE** /api/v1/admin/deals/{id} | 
*DefaultApi* | [**destroyAdminFavorites**](docs/DefaultApi.md#destroyadminfavorites) | **DELETE** /api/v1/admin/favorites/{id} | 
*DefaultApi* | [**destroyAdminFinancialStats**](docs/DefaultApi.md#destroyadminfinancialstats) | **DELETE** /api/v1/admin/financial_stats/{id} | 
*DefaultApi* | [**destroyAdminFoiaContacts**](docs/DefaultApi.md#destroyadminfoiacontacts) | **DELETE** /api/v1/admin/foia_contacts/{id} | 
*DefaultApi* | [**destroyAdminFoiaLabels**](docs/DefaultApi.md#destroyadminfoialabels) | **DELETE** /api/v1/admin/foia_labels/{id} | 
*DefaultApi* | [**destroyAdminFoiaRequests**](docs/DefaultApi.md#destroyadminfoiarequests) | **DELETE** /api/v1/admin/foia_requests/{id} | 
*DefaultApi* | [**destroyAdminGameContract**](docs/DefaultApi.md#destroyadmingamecontract) | **DELETE** /api/v1/admin/game_contracts/{id} | 
*DefaultApi* | [**destroyAdminImpersonations**](docs/DefaultApi.md#destroyadminimpersonations) | **DELETE** /api/v1/admin/impersonations | 
*DefaultApi* | [**destroyAdminIncomeReport**](docs/DefaultApi.md#destroyadminincomereport) | **DELETE** /api/v1/admin/income_reports/{id} | 
*DefaultApi* | [**destroyAdminNote**](docs/DefaultApi.md#destroyadminnote) | **DELETE** /api/v1/admin/notes/{id} | 
*DefaultApi* | [**destroyAdminPlayer**](docs/DefaultApi.md#destroyadminplayer) | **DELETE** /api/v1/admin/players/{id} | 
*DefaultApi* | [**destroyAdminPlayerStats**](docs/DefaultApi.md#destroyadminplayerstats) | **DELETE** /api/v1/admin/player_stats/{id} | 
*DefaultApi* | [**destroyAdminPosition**](docs/DefaultApi.md#destroyadminposition) | **DELETE** /api/v1/admin/positions/{id} | 
*DefaultApi* | [**destroyAdminPositionTypes**](docs/DefaultApi.md#destroyadminpositiontypes) | **DELETE** /api/v1/admin/position_types/{id} | 
*DefaultApi* | [**destroyAdminRawContract**](docs/DefaultApi.md#destroyadminrawcontract) | **DELETE** /api/v1/admin/raw_contracts/{id} | 
*DefaultApi* | [**destroyAdminRequestedItem**](docs/DefaultApi.md#destroyadminrequesteditem) | **DELETE** /api/v1/admin/requested_items/{id} | 
*DefaultApi* | [**destroyAdminRequestedItemRiNote**](docs/DefaultApi.md#destroyadminrequesteditemrinote) | **DELETE** /api/v1/admin/requested_items/{requested_item_id}/ri_note | 
*DefaultApi* | [**destroyAdminSchoolDeal**](docs/DefaultApi.md#destroyadminschooldeal) | **DELETE** /api/v1/admin/schools/{school_id}/deals/{id} | 
*DefaultApi* | [**destroyAdminSchoolGame**](docs/DefaultApi.md#destroyadminschoolgame) | **DELETE** /api/v1/admin/schools/{school_id}/games/{id} | 
*DefaultApi* | [**destroyAdminSchoolGroups**](docs/DefaultApi.md#destroyadminschoolgroups) | **DELETE** /api/v1/admin/school_groups/{id} | 
*DefaultApi* | [**destroyAdminSchoolNames**](docs/DefaultApi.md#destroyadminschoolnames) | **DELETE** /api/v1/admin/school_names/{id} | 
*DefaultApi* | [**destroyAdminSchoolRevenueYear**](docs/DefaultApi.md#destroyadminschoolrevenueyear) | **DELETE** /api/v1/admin/schools/{schoolId}/revenue/destroy_school_financial_data | 
*DefaultApi* | [**destroyAdminScraperJob**](docs/DefaultApi.md#destroyadminscraperjob) | **DELETE** /api/v1/admin/scrapers/jobs/{job_name} | 
*DefaultApi* | [**destroyAdminSport**](docs/DefaultApi.md#destroyadminsport) | **DELETE** /api/v1/admin/sports/{id} | 
*DefaultApi* | [**destroyAdminSubdivisionMembership**](docs/DefaultApi.md#destroyadminsubdivisionmembership) | **DELETE** /api/v1/admin/subdivision_memberships/{id} | 
*DefaultApi* | [**destroyAdminSystemSettingLicenseAgreement**](docs/DefaultApi.md#destroyadminsystemsettinglicenseagreement) | **DELETE** /api/v1/admin/system_setting/license_agreement | 
*DefaultApi* | [**destroyAdminTerminationAgreement**](docs/DefaultApi.md#destroyadminterminationagreement) | **DELETE** /api/v1/admin/termination_agreements/{id} | 
*DefaultApi* | [**destroyAdminUpload**](docs/DefaultApi.md#destroyadminupload) | **DELETE** /api/v1/admin/uploads/{id} | 
*DefaultApi* | [**destroyAdminUser**](docs/DefaultApi.md#destroyadminuser) | **DELETE** /api/v1/admin/users/{id} | 
*DefaultApi* | [**destroyAdminVendorDeal**](docs/DefaultApi.md#destroyadminvendordeal) | **DELETE** /api/v1/admin/vendors/{vendor_id}/deals/{id} | 
*DefaultApi* | [**destroyAdminVendors**](docs/DefaultApi.md#destroyadminvendors) | **DELETE** /api/v1/admin/vendors/{id} | 
*DefaultApi* | [**destroyAdminYoutubeVideo**](docs/DefaultApi.md#destroyadminyoutubevideo) | **DELETE** /api/v1/admin/youtube_videos/{id} | 
*DefaultApi* | [**destroyDealDetailAdminDeal**](docs/DefaultApi.md#destroydealdetailadmindeal) | **DELETE** /api/v1/admin/deals/{id}/destroy_deal_detail | 
*DefaultApi* | [**downloadAdminCoachContractsCsvTemplate**](docs/DefaultApi.md#downloadadmincoachcontractscsvtemplate) | **GET** /api/v1/admin/coach_contracts/download_csv_template | 
*DefaultApi* | [**downloadAdminCoachContractsOutsideIncomeCsvTemplate**](docs/DefaultApi.md#downloadadmincoachcontractsoutsideincomecsvtemplate) | **GET** /api/v1/admin/coach_contracts/outside_income_csv_template | 
*DefaultApi* | [**downloadAdminFinancialStatsCsvTemplate**](docs/DefaultApi.md#downloadadminfinancialstatscsvtemplate) | **GET** /api/v1/admin/financial_stats/download_csv_template | 
*DefaultApi* | [**downloadAdminGameContractsUploaderCsvTemplate**](docs/DefaultApi.md#downloadadmingamecontractsuploadercsvtemplate) | **GET** /api/v1/admin/game_contracts_uploader/download_csv_template | 
*DefaultApi* | [**downloadAdminUploads**](docs/DefaultApi.md#downloadadminuploads) | **POST** /api/v1/admin/uploads/download | 
*DefaultApi* | [**downloadRawContractFile**](docs/DefaultApi.md#downloadrawcontractfile) | **GET** /api/v1/raw_contracts/{raw_contractId}/download | 
*DefaultApi* | [**editAdminPlayerStats**](docs/DefaultApi.md#editadminplayerstats) | **GET** /api/v1/admin/player_stats/{id}/edit | 
*DefaultApi* | [**editAdminPositionTypes**](docs/DefaultApi.md#editadminpositiontypes) | **GET** /api/v1/admin/position_types/{id}/edit | 
*DefaultApi* | [**editAdminSport**](docs/DefaultApi.md#editadminsport) | **GET** /api/v1/admin/sports/{id}/edit | 
*DefaultApi* | [**enrichGamePostSearches**](docs/DefaultApi.md#enrichgamepostsearchesoperation) | **POST** /api/v1/game_post_searches/enrichment | 
*DefaultApi* | [**exportAdminContractRequestSearchesCoaches**](docs/DefaultApi.md#exportadmincontractrequestsearchescoaches) | **POST** /api/v1/admin/contract_request_searches/export_coaches | 
*DefaultApi* | [**exportAdminSchoolGames**](docs/DefaultApi.md#exportadminschoolgames) | **POST** /api/v1/admin/schools/{school_id}/games/export | 
*DefaultApi* | [**exportRevenueSearches**](docs/DefaultApi.md#exportrevenuesearches) | **GET** /api/v1/revenue_searches/export | 
*DefaultApi* | [**filterOptionsAdminPlayerStats**](docs/DefaultApi.md#filteroptionsadminplayerstats) | **GET** /api/v1/admin/player_stats/filter_options | 
*DefaultApi* | [**getAccount**](docs/DefaultApi.md#getaccount) | **GET** /api/v1/accounts/{id} | 
*DefaultApi* | [**getAccountUserActivation**](docs/DefaultApi.md#getaccountuseractivation) | **GET** /api/v1/account_user_activation | 
*DefaultApi* | [**getAccountUsers**](docs/DefaultApi.md#getaccountusers) | **GET** /api/v1/account_users | 
*DefaultApi* | [**getAccounts**](docs/DefaultApi.md#getaccounts) | **GET** /api/v1/accounts | 
*DefaultApi* | [**getAdminCoach**](docs/DefaultApi.md#getadmincoach) | **GET** /api/v1/admin/coaches/{id} | 
*DefaultApi* | [**getAdminCoachMergeLog**](docs/DefaultApi.md#getadmincoachmergelog) | **GET** /api/v1/admin/coach_merge_logs/{id} | 
*DefaultApi* | [**getAdminConferences**](docs/DefaultApi.md#getadminconferences) | **GET** /api/v1/admin/conferences/{id} | 
*DefaultApi* | [**getAdminConferenceships**](docs/DefaultApi.md#getadminconferenceships) | **GET** /api/v1/admin/conferenceships/{id} | 
*DefaultApi* | [**getAdminContract**](docs/DefaultApi.md#getadmincontract) | **GET** /api/v1/admin/contracts/{id} | 
*DefaultApi* | [**getAdminContractRequestSearchesOptions**](docs/DefaultApi.md#getadmincontractrequestsearchesoptions) | **GET** /api/v1/admin/contract_request_searches/options | 
*DefaultApi* | [**getAdminDealStatusesOptions**](docs/DefaultApi.md#getadmindealstatusesoptions) | **GET** /api/v1/admin/deal_statuses/options | 
*DefaultApi* | [**getAdminDealsOptions**](docs/DefaultApi.md#getadmindealsoptions) | **GET** /api/v1/admin/deals/options | 
*DefaultApi* | [**getAdminDeskReport**](docs/DefaultApi.md#getadmindeskreport) | **GET** /api/v1/admin/desk_reports/{uuid} | 
*DefaultApi* | [**getAdminDeskReportActivity**](docs/DefaultApi.md#getadmindeskreportactivity) | **GET** /api/v1/admin/desk_reports/{uuid}/activity | 
*DefaultApi* | [**getAdminDeskReportActivitySummaries**](docs/DefaultApi.md#getadmindeskreportactivitysummaries) | **GET** /api/v1/admin/desk_reports/activity_summaries | 
*DefaultApi* | [**getAdminDeskReports**](docs/DefaultApi.md#getadmindeskreports) | **GET** /api/v1/admin/desk_reports | 
*DefaultApi* | [**getAdminDeskRequests**](docs/DefaultApi.md#getadmindeskrequests) | **GET** /api/v1/admin/desk_requests | 
*DefaultApi* | [**getAdminDownload**](docs/DefaultApi.md#getadmindownload) | **GET** /api/v1/admin/downloads/{id} | 
*DefaultApi* | [**getAdminFavorites**](docs/DefaultApi.md#getadminfavorites) | **GET** /api/v1/admin/favorites/{id} | 
*DefaultApi* | [**getAdminFavoritesOptions**](docs/DefaultApi.md#getadminfavoritesoptions) | **GET** /api/v1/admin/favorites/options | 
*DefaultApi* | [**getAdminFoiaLabels**](docs/DefaultApi.md#getadminfoialabels) | **GET** /api/v1/admin/foia_labels/{id} | 
*DefaultApi* | [**getAdminFoiaRequestBuilderFormOptions**](docs/DefaultApi.md#getadminfoiarequestbuilderformoptions) | **GET** /api/v1/admin/foia_request_builder/form_options | 
*DefaultApi* | [**getAdminFoiaRequestBuilderLog**](docs/DefaultApi.md#getadminfoiarequestbuilderlog) | **GET** /api/v1/admin/foia_request_builder_logs/{id} | 
*DefaultApi* | [**getAdminFoiaRequestCoaches**](docs/DefaultApi.md#getadminfoiarequestcoaches) | **GET** /api/v1/admin/foia_requests/{id}/coaches | 
*DefaultApi* | [**getAdminFoiaRequestFinancials**](docs/DefaultApi.md#getadminfoiarequestfinancials) | **GET** /api/v1/admin/foia_requests/{id}/financials | 
*DefaultApi* | [**getAdminFoiaRequestGames**](docs/DefaultApi.md#getadminfoiarequestgames) | **GET** /api/v1/admin/foia_requests/{id}/games | 
*DefaultApi* | [**getAdminFoiaRequestText**](docs/DefaultApi.md#getadminfoiarequesttext) | **GET** /api/v1/admin/foia_requests/{id}/text | 
*DefaultApi* | [**getAdminFoiaRequests**](docs/DefaultApi.md#getadminfoiarequests) | **GET** /api/v1/admin/foia_requests/{id} | 
*DefaultApi* | [**getAdminGameContract**](docs/DefaultApi.md#getadmingamecontract) | **GET** /api/v1/admin/game_contracts/{id} | 
*DefaultApi* | [**getAdminGameContractSeries**](docs/DefaultApi.md#getadmingamecontractseries) | **GET** /api/v1/admin/game_contracts/{id}/series | 
*DefaultApi* | [**getAdminGameContractsUploader**](docs/DefaultApi.md#getadmingamecontractsuploader) | **GET** /api/v1/admin/game_contracts_uploader | 
*DefaultApi* | [**getAdminGamesMassUpdateStatus**](docs/DefaultApi.md#getadmingamesmassupdatestatus) | **GET** /api/v1/admin/games/mass_update | 
*DefaultApi* | [**getAdminGamesUploadStatus**](docs/DefaultApi.md#getadmingamesuploadstatus) | **GET** /api/v1/admin/games/upload | 
*DefaultApi* | [**getAdminIncomeReport**](docs/DefaultApi.md#getadminincomereport) | **GET** /api/v1/admin/income_reports/{id} | 
*DefaultApi* | [**getAdminInvoice**](docs/DefaultApi.md#getadmininvoice) | **GET** /api/v1/admin/invoices/{invoiceId} | 
*DefaultApi* | [**getAdminInvoices**](docs/DefaultApi.md#getadmininvoices) | **GET** /api/v1/admin/invoices | 
*DefaultApi* | [**getAdminPlayer**](docs/DefaultApi.md#getadminplayer) | **GET** /api/v1/admin/players/{id} | 
*DefaultApi* | [**getAdminPlayerFormOptions**](docs/DefaultApi.md#getadminplayerformoptions) | **GET** /api/v1/admin/players/form_options | 
*DefaultApi* | [**getAdminPlayersUploadStatus**](docs/DefaultApi.md#getadminplayersuploadstatus) | **GET** /api/v1/admin/players/upload | 
*DefaultApi* | [**getAdminPosition**](docs/DefaultApi.md#getadminposition) | **GET** /api/v1/admin/positions/{id} | 
*DefaultApi* | [**getAdminPositionCopyOptions**](docs/DefaultApi.md#getadminpositioncopyoptions) | **GET** /api/v1/admin/positions/copy_for_year | 
*DefaultApi* | [**getAdminRankingsUploadInfo**](docs/DefaultApi.md#getadminrankingsuploadinfo) | **GET** /api/v1/admin/rankings/upload | 
*DefaultApi* | [**getAdminRawContractText**](docs/DefaultApi.md#getadminrawcontracttext) | **GET** /api/v1/admin/raw_contracts/{id}/text | 
*DefaultApi* | [**getAdminRequestedItemRiNote**](docs/DefaultApi.md#getadminrequesteditemrinote) | **GET** /api/v1/admin/requested_items/{requested_item_id}/ri_note | 
*DefaultApi* | [**getAdminSchoolGame**](docs/DefaultApi.md#getadminschoolgame) | **GET** /api/v1/admin/schools/{school_id}/games/{id} | 
*DefaultApi* | [**getAdminSchoolNames**](docs/DefaultApi.md#getadminschoolnames) | **GET** /api/v1/admin/school_names/{id} | 
*DefaultApi* | [**getAdminSchoolRevenue**](docs/DefaultApi.md#getadminschoolrevenue) | **GET** /api/v1/admin/schools/{schoolId}/revenue | 
*DefaultApi* | [**getAdminSchools**](docs/DefaultApi.md#getadminschools) | **GET** /api/v1/admin/schools/{id} | 
*DefaultApi* | [**getAdminSeasonStatsImports**](docs/DefaultApi.md#getadminseasonstatsimports) | **GET** /api/v1/admin/season_stats_imports | 
*DefaultApi* | [**getAdminSport**](docs/DefaultApi.md#getadminsport) | **GET** /api/v1/admin/sports/{id} | 
*DefaultApi* | [**getAdminSystemSetting**](docs/DefaultApi.md#getadminsystemsetting) | **GET** /api/v1/admin/system_setting | 
*DefaultApi* | [**getAdminTerminationAgreement**](docs/DefaultApi.md#getadminterminationagreement) | **GET** /api/v1/admin/termination_agreements/{id} | 
*DefaultApi* | [**getAdminUser**](docs/DefaultApi.md#getadminuser) | **GET** /api/v1/admin/users/{id} | 
*DefaultApi* | [**getAdminVendors**](docs/DefaultApi.md#getadminvendors) | **GET** /api/v1/admin/vendors/{id} | 
*DefaultApi* | [**getAdminVendorsOptions**](docs/DefaultApi.md#getadminvendorsoptions) | **GET** /api/v1/admin/vendors/options | 
*DefaultApi* | [**getAdministrator**](docs/DefaultApi.md#getadministrator) | **GET** /api/v1/administrators/{administratorId} | 
*DefaultApi* | [**getAdministratorSearches**](docs/DefaultApi.md#getadministratorsearches) | **GET** /api/v1/administrator_searches | 
*DefaultApi* | [**getAdministrators**](docs/DefaultApi.md#getadministrators) | **GET** /api/v1/administrators | 
*DefaultApi* | [**getAthleticProfileReport**](docs/DefaultApi.md#getathleticprofilereport) | **GET** /api/v1/athletic_profile_searches/{athleticProfileSearchId}/report | 
*DefaultApi* | [**getAthleticProfileSearch**](docs/DefaultApi.md#getathleticprofilesearch) | **GET** /api/v1/athletic_profile_searches/{athleticProfileSearchId} | 
*DefaultApi* | [**getAuditedFinancialReportStatus**](docs/DefaultApi.md#getauditedfinancialreportstatus) | **GET** /api/v1/audited_financial_report_statuses/{auditedFinancialReportStatusId} | 
*DefaultApi* | [**getAuditedFinancialReportStatuses**](docs/DefaultApi.md#getauditedfinancialreportstatuses) | **GET** /api/v1/audited_financial_report_statuses | 
*DefaultApi* | [**getCashflow**](docs/DefaultApi.md#getcashflow) | **GET** /api/v1/cashflows/{cashflowId} | 
*DefaultApi* | [**getCashflowGroups**](docs/DefaultApi.md#getcashflowgroups) | **GET** /api/v1/cashflow_groups | 
*DefaultApi* | [**getCashflows**](docs/DefaultApi.md#getcashflows) | **GET** /api/v1/cashflows | 
*DefaultApi* | [**getCategories**](docs/DefaultApi.md#getcategories) | **GET** /central_jobs/categories | List all categories
*DefaultApi* | [**getCoach**](docs/DefaultApi.md#getcoach) | **GET** /api/v1/coaches/{coachId} | 
*DefaultApi* | [**getCoachCompensation**](docs/DefaultApi.md#getcoachcompensation) | **GET** /api/v1/coach_compensations/get_coach_compensation | 
*DefaultApi* | [**getCoachSearch**](docs/DefaultApi.md#getcoachsearch) | **GET** /api/v1/coach_searches/{id} | 
*DefaultApi* | [**getCoachSearchColi**](docs/DefaultApi.md#getcoachsearchcoli) | **GET** /api/v1/coach_searches/{id}/coli | 
*DefaultApi* | [**getCoachSearchCompensation**](docs/DefaultApi.md#getcoachsearchcompensation) | **GET** /api/v1/coach_searches/{id}/compensation | 
*DefaultApi* | [**getCoachSearchCoworkerHistory**](docs/DefaultApi.md#getcoachsearchcoworkerhistory) | **GET** /api/v1/coach_searches/{id}/coworker_history | 
*DefaultApi* | [**getCoachSearchOverview**](docs/DefaultApi.md#getcoachsearchoverview) | **GET** /api/v1/coach_searches/{id}/overview | 
*DefaultApi* | [**getCoachSearchRecord**](docs/DefaultApi.md#getcoachsearchrecord) | **GET** /api/v1/coach_searches/{id}/record | 
*DefaultApi* | [**getCoachSearchRecruiting**](docs/DefaultApi.md#getcoachsearchrecruiting) | **GET** /api/v1/coach_searches/{id}/recruiting | 
*DefaultApi* | [**getCoachSearchVideos**](docs/DefaultApi.md#getcoachsearchvideos) | **GET** /api/v1/coach_searches/{id}/videos | 
*DefaultApi* | [**getCoachSearches**](docs/DefaultApi.md#getcoachsearches) | **GET** /api/v1/coach_searches | 
*DefaultApi* | [**getCoaches**](docs/DefaultApi.md#getcoaches) | **GET** /api/v1/coaches | 
*DefaultApi* | [**getCompensation**](docs/DefaultApi.md#getcompensation) | **GET** /api/v1/compensations/{compensationId} | 
*DefaultApi* | [**getCompensationComparisons**](docs/DefaultApi.md#getcompensationcomparisons) | **GET** /api/v1/compensation_comparisons | 
*DefaultApi* | [**getCompensations**](docs/DefaultApi.md#getcompensations) | **GET** /api/v1/compensations | 
*DefaultApi* | [**getConference**](docs/DefaultApi.md#getconference) | **GET** /api/v1/conferences/{conferenceId} | 
*DefaultApi* | [**getConferenceAdminCompensation**](docs/DefaultApi.md#getconferenceadmincompensation) | **GET** /api/v1/conferences/{conferenceId}/admin_compensation | 
*DefaultApi* | [**getConferenceCashflowStats**](docs/DefaultApi.md#getconferencecashflowstats) | **GET** /api/v1/conferences/{conferenceId}/cashflow_stats | 
*DefaultApi* | [**getConferenceDepartmentStaff**](docs/DefaultApi.md#getconferencedepartmentstaff) | **GET** /api/v1/conferences/{conferenceId}/department_staff | 
*DefaultApi* | [**getConferenceDirectorsCup**](docs/DefaultApi.md#getconferencedirectorscup) | **GET** /api/v1/conferences/{conferenceId}/directors_cup | 
*DefaultApi* | [**getConferencePositionStats**](docs/DefaultApi.md#getconferencepositionstats) | **GET** /api/v1/conferences/{conferenceId}/position_stats | 
*DefaultApi* | [**getConferenceSportCompensation**](docs/DefaultApi.md#getconferencesportcompensation) | **GET** /api/v1/conferences/{conferenceId}/sport_compensation | 
*DefaultApi* | [**getConferences**](docs/DefaultApi.md#getconferences) | **GET** /api/v1/conferences | 
*DefaultApi* | [**getConferenceship**](docs/DefaultApi.md#getconferenceship) | **GET** /api/v1/conferenceships/{conferenceshipId} | 
*DefaultApi* | [**getConferenceships**](docs/DefaultApi.md#getconferenceships) | **GET** /api/v1/conferenceships | 
*DefaultApi* | [**getContact**](docs/DefaultApi.md#getcontact) | **GET** /api/v1/contacts/{contactId} | 
*DefaultApi* | [**getContactSearchCoachOptions**](docs/DefaultApi.md#getcontactsearchcoachoptions) | **GET** /api/v1/contact_searches/coach_options | 
*DefaultApi* | [**getContactSearches**](docs/DefaultApi.md#getcontactsearches) | **GET** /api/v1/contact_searches | 
*DefaultApi* | [**getContacts**](docs/DefaultApi.md#getcontacts) | **GET** /api/v1/contacts | 
*DefaultApi* | [**getContract**](docs/DefaultApi.md#getcontract) | **GET** /api/v1/contracts/{contractId} | 
*DefaultApi* | [**getContractVerifications**](docs/DefaultApi.md#getcontractverifications) | **GET** /api/v1/raw_contracts/{raw_contractId}/verifications | List the contract\&#39;s verification history
*DefaultApi* | [**getContracts**](docs/DefaultApi.md#getcontracts) | **GET** /api/v1/contracts | 
*DefaultApi* | [**getDeal**](docs/DefaultApi.md#getdeal) | **GET** /api/v1/deals/{dealId} | 
*DefaultApi* | [**getDealSearches**](docs/DefaultApi.md#getdealsearches) | **GET** /api/v1/deal_searches | 
*DefaultApi* | [**getDealStatus**](docs/DefaultApi.md#getdealstatus) | **GET** /api/v1/deal_statuses/{dealStatusId} | 
*DefaultApi* | [**getDealStatuses**](docs/DefaultApi.md#getdealstatuses) | **GET** /api/v1/deal_statuses | 
*DefaultApi* | [**getDealVerifications**](docs/DefaultApi.md#getdealverifications) | **GET** /api/v1/deals/{dealId}/verifications | List the deal\&#39;s verification history
*DefaultApi* | [**getDeals**](docs/DefaultApi.md#getdeals) | **GET** /api/v1/deals | 
*DefaultApi* | [**getDepartmentSearches**](docs/DefaultApi.md#getdepartmentsearches) | **GET** /api/v1/department_searches | 
*DefaultApi* | [**getDeskReport**](docs/DefaultApi.md#getdeskreport) | **GET** /api/v1/desk_reports/{uuid} | 
*DefaultApi* | [**getDeskReportDownloadsZip**](docs/DefaultApi.md#getdeskreportdownloadszip) | **GET** /api/v1/desk_reports/{uuid}/downloads.zip | 
*DefaultApi* | [**getDeskReports**](docs/DefaultApi.md#getdeskreports) | **GET** /api/v1/desk_reports | 
*DefaultApi* | [**getDeskRequests**](docs/DefaultApi.md#getdeskrequests) | **GET** /api/v1/desk_requests | 
*DefaultApi* | [**getDivision**](docs/DefaultApi.md#getdivision) | **GET** /api/v1/divisions/{divisionId} | 
*DefaultApi* | [**getDivisions**](docs/DefaultApi.md#getdivisions) | **GET** /api/v1/divisions | 
*DefaultApi* | [**getEarnedIncentives**](docs/DefaultApi.md#getearnedincentives) | **GET** /api/v1/earned_incentives | 
*DefaultApi* | [**getEditAccountUser**](docs/DefaultApi.md#geteditaccountuser) | **GET** /api/v1/account_users/{accountUserId}/edit | 
*DefaultApi* | [**getFavorites**](docs/DefaultApi.md#getfavorites) | **GET** /api/v1/favorites | 
*DefaultApi* | [**getFavoritesCategories**](docs/DefaultApi.md#getfavoritescategories) | **GET** /api/v1/favorites_categories | 
*DefaultApi* | [**getFilterOptions**](docs/DefaultApi.md#getfilteroptions) | **GET** /api/v1/filter_options | 
*DefaultApi* | [**getFilterOptionsAllSchools**](docs/DefaultApi.md#getfilteroptionsallschools) | **GET** /api/v1/filter_options/all_schools | 
*DefaultApi* | [**getFilterOptionsConferences**](docs/DefaultApi.md#getfilteroptionsconferences) | **GET** /api/v1/filter_options/conferences | 
*DefaultApi* | [**getFilterOptionsDealTypes**](docs/DefaultApi.md#getfilteroptionsdealtypes) | **GET** /api/v1/filter_options/deal_types | 
*DefaultApi* | [**getFilterOptionsFoiaRequestableDealTypes**](docs/DefaultApi.md#getfilteroptionsfoiarequestabledealtypes) | **GET** /api/v1/filter_options/foia_requestable_deal_types | 
*DefaultApi* | [**getFilterOptionsGameTypes**](docs/DefaultApi.md#getfilteroptionsgametypes) | **GET** /api/v1/filter_options/game_types | 
*DefaultApi* | [**getFilterOptionsSchoolGroups**](docs/DefaultApi.md#getfilteroptionsschoolgroups) | **GET** /api/v1/filter_options/school_groups | 
*DefaultApi* | [**getFilterOptionsSchools**](docs/DefaultApi.md#getfilteroptionsschools) | **GET** /api/v1/filter_options/schools | 
*DefaultApi* | [**getFilterOptionsStates**](docs/DefaultApi.md#getfilteroptionsstates) | **GET** /api/v1/filter_options/states | 
*DefaultApi* | [**getFilterOptionsSubdivisions**](docs/DefaultApi.md#getfilteroptionssubdivisions) | **GET** /api/v1/filter_options/subdivisions | 
*DefaultApi* | [**getFilterOptionsVendors**](docs/DefaultApi.md#getfilteroptionsvendors) | **GET** /api/v1/filter_options/vendors | 
*DefaultApi* | [**getFinancialSearches**](docs/DefaultApi.md#getfinancialsearches) | **GET** /api/v1/financial_searches | 
*DefaultApi* | [**getFoiaLabel**](docs/DefaultApi.md#getfoialabel) | **GET** /api/v1/foia_labels/{foiaLabelId} | 
*DefaultApi* | [**getFoiaLabels**](docs/DefaultApi.md#getfoialabels) | **GET** /api/v1/foia_labels | 
*DefaultApi* | [**getFoiaRequest**](docs/DefaultApi.md#getfoiarequest) | **GET** /api/v1/foia_requests/{foiaRequestId} | 
*DefaultApi* | [**getFoiaRequestFollowupSentEventCapabilities**](docs/DefaultApi.md#getfoiarequestfollowupsenteventcapabilities) | **GET** /api/v1/admin/foia_requests/followup_sent_events/capabilities | Read the sent follow-up event protocol version
*DefaultApi* | [**getFoiaRequests**](docs/DefaultApi.md#getfoiarequests) | **GET** /api/v1/foia_requests | 
*DefaultApi* | [**getFrsExportSchoolSearch**](docs/DefaultApi.md#getfrsexportschoolsearch) | **GET** /api/v1/frs_exports/school_search | 
*DefaultApi* | [**getFrsExports**](docs/DefaultApi.md#getfrsexports) | **GET** /api/v1/frs_exports | 
*DefaultApi* | [**getGadSearchDetail**](docs/DefaultApi.md#getgadsearchdetail) | **GET** /api/v1/gad_searches/{id}/detail | 
*DefaultApi* | [**getGadSearchSeasonFacets**](docs/DefaultApi.md#getgadsearchseasonfacets) | **GET** /api/v1/gad_searches/season_facets | 
*DefaultApi* | [**getGadSearches**](docs/DefaultApi.md#getgadsearches) | **GET** /api/v1/gad_searches | 
*DefaultApi* | [**getGame**](docs/DefaultApi.md#getgame) | **GET** /api/v1/games/{gameId} | 
*DefaultApi* | [**getGameContract**](docs/DefaultApi.md#getgamecontract) | **GET** /api/v1/game_contracts/{game_contractId} | 
*DefaultApi* | [**getGameContractSeries**](docs/DefaultApi.md#getgamecontractseries) | **GET** /api/v1/game_contracts/{game_contractId}/series | 
*DefaultApi* | [**getGameContracts**](docs/DefaultApi.md#getgamecontracts) | **GET** /api/v1/game_contracts | 
*DefaultApi* | [**getGamePost**](docs/DefaultApi.md#getgamepost) | **GET** /api/v1/game_posts/{gamePostId} | 
*DefaultApi* | [**getGamePostSearch**](docs/DefaultApi.md#getgamepostsearch) | **GET** /api/v1/game_post_searches/{gamePostSearchId} | 
*DefaultApi* | [**getGamePostSearchAvailabilities**](docs/DefaultApi.md#getgamepostsearchavailabilities) | **GET** /api/v1/game_post_searches/availabilities | 
*DefaultApi* | [**getGamePostSearches**](docs/DefaultApi.md#getgamepostsearches) | **GET** /api/v1/game_post_searches | 
*DefaultApi* | [**getGamePosts**](docs/DefaultApi.md#getgameposts) | **GET** /api/v1/game_posts | 
*DefaultApi* | [**getGames**](docs/DefaultApi.md#getgames) | **GET** /api/v1/games | 
*DefaultApi* | [**getGamesAvailableContracts**](docs/DefaultApi.md#getgamesavailablecontracts) | **GET** /api/v1/games/available_contracts | 
*DefaultApi* | [**getGuaranteeBenchmarks**](docs/DefaultApi.md#getguaranteebenchmarks) | **GET** /api/v1/guarantee_benchmarks | 
*DefaultApi* | [**getGuaranteeEconomics**](docs/DefaultApi.md#getguaranteeeconomics) | **GET** /api/v1/guarantee_economics | 
*DefaultApi* | [**getIncomeReport**](docs/DefaultApi.md#getincomereport) | **GET** /api/v1/income_reports/{incomeReportId} | 
*DefaultApi* | [**getIncomeReports**](docs/DefaultApi.md#getincomereports) | **GET** /api/v1/income_reports | 
*DefaultApi* | [**getJobPost**](docs/DefaultApi.md#getjobpost) | **GET** /central_jobs/job_posts/{jobPostId} | Get a job post
*DefaultApi* | [**getJobPostDisagreements**](docs/DefaultApi.md#getjobpostdisagreements) | **GET** /central_jobs/job_posts/disagreements | List unresolved Jev/ML athletics classification disagreements
*DefaultApi* | [**getJobPosts**](docs/DefaultApi.md#getjobposts) | **GET** /central_jobs/job_posts | List all job posts
*DefaultApi* | [**getLadFilterOptions**](docs/DefaultApi.md#getladfilteroptions) | **GET** /api/v1/lad_filter_options | 
*DefaultApi* | [**getNcaaFinancialReportStatus**](docs/DefaultApi.md#getncaafinancialreportstatus) | **GET** /api/v1/ncaa_financial_report_statuses/{ncaaFinancialReportStatusId} | 
*DefaultApi* | [**getNcaaFinancialReportStatuses**](docs/DefaultApi.md#getncaafinancialreportstatuses) | **GET** /api/v1/ncaa_financial_report_statuses | 
*DefaultApi* | [**getNewAccountUser**](docs/DefaultApi.md#getnewaccountuser) | **GET** /api/v1/account_users/new | 
*DefaultApi* | [**getNewsFeed**](docs/DefaultApi.md#getnewsfeed) | **GET** /wi_jobs/news_feeds/{newsFeedId} | Get a news feed
*DefaultApi* | [**getNote**](docs/DefaultApi.md#getnote) | **GET** /api/v1/notes | 
*DefaultApi* | [**getPosition**](docs/DefaultApi.md#getposition) | **GET** /api/v1/positions/{positionId} | 
*DefaultApi* | [**getPositionTypes**](docs/DefaultApi.md#getpositiontypes) | **GET** /api/v1/position_types | 
*DefaultApi* | [**getPositions**](docs/DefaultApi.md#getpositions) | **GET** /api/v1/positions | 
*DefaultApi* | [**getPostseasonResults**](docs/DefaultApi.md#getpostseasonresults) | **GET** /api/v1/postseason_results | 
*DefaultApi* | [**getRawContract**](docs/DefaultApi.md#getrawcontract) | **GET** /api/v1/raw_contracts/{raw_contractId} | 
*DefaultApi* | [**getRawContractOcrText**](docs/DefaultApi.md#getrawcontractocrtext) | **GET** /api/v1/raw_contracts/{raw_contractId}/ocr_text | 
*DefaultApi* | [**getRawContracts**](docs/DefaultApi.md#getrawcontracts) | **GET** /api/v1/raw_contracts | 
*DefaultApi* | [**getReconciliationPositions**](docs/DefaultApi.md#getreconciliationpositions) | **GET** /api/v1/reconciliation_positions | 
*DefaultApi* | [**getRequestedItem**](docs/DefaultApi.md#getrequesteditem) | **GET** /api/v1/requested_items/{requestedItemId} | 
*DefaultApi* | [**getRequestedItemReviewContext**](docs/DefaultApi.md#getrequesteditemreviewcontext) | **GET** /api/v1/requested_items/{requestedItemId}/review_context | 
*DefaultApi* | [**getRequestedItemRiNote**](docs/DefaultApi.md#getrequesteditemrinote) | **GET** /api/v1/requested_items/{requestedItemId}/ri_note | 
*DefaultApi* | [**getRequestedItems**](docs/DefaultApi.md#getrequesteditems) | **GET** /api/v1/requested_items | 
*DefaultApi* | [**getRevenueSearch**](docs/DefaultApi.md#getrevenuesearch) | **GET** /api/v1/revenue_searches/{revenueSearchId} | 
*DefaultApi* | [**getRevenueSearches**](docs/DefaultApi.md#getrevenuesearches) | **GET** /api/v1/revenue_searches | 
*DefaultApi* | [**getScheduleGrid**](docs/DefaultApi.md#getschedulegrid) | **GET** /api/v1/schedule_grid/{sport_name} | 
*DefaultApi* | [**getScheduleGridAvailableSchools**](docs/DefaultApi.md#getschedulegridavailableschools) | **GET** /api/v1/schedule_grid/{sport_name}/available_schools | 
*DefaultApi* | [**getScheduleGridCompleted**](docs/DefaultApi.md#getschedulegridcompleted) | **GET** /api/v1/schedule_grid/{sport_name}/completed | 
*DefaultApi* | [**getScheduleUpdates**](docs/DefaultApi.md#getscheduleupdates) | **GET** /api/v1/schedule_updates | 
*DefaultApi* | [**getSchedulingContacts**](docs/DefaultApi.md#getschedulingcontacts) | **GET** /api/v1/scheduling_contacts | 
*DefaultApi* | [**getSchool**](docs/DefaultApi.md#getschool) | **GET** /api/v1/schools/{schoolId} | 
*DefaultApi* | [**getSchoolAlternateNames**](docs/DefaultApi.md#getschoolalternatenames) | **GET** /api/v1/schools/{schoolId}/alternate_names | 
*DefaultApi* | [**getSchoolDepartmentAdministrators**](docs/DefaultApi.md#getschooldepartmentadministrators) | **GET** /api/v1/schools/{schoolId}/department_administrators | 
*DefaultApi* | [**getSchoolDepartmentCoaches**](docs/DefaultApi.md#getschooldepartmentcoaches) | **GET** /api/v1/schools/{schoolId}/department_coaches | 
*DefaultApi* | [**getSchoolDepartmentFinancials**](docs/DefaultApi.md#getschooldepartmentfinancials) | **GET** /api/v1/schools/{schoolId}/department_financials | 
*DefaultApi* | [**getSchoolDepartmentGuarantees**](docs/DefaultApi.md#getschooldepartmentguarantees) | **GET** /api/v1/schools/{schoolId}/department_guarantees | 
*DefaultApi* | [**getSchoolDepartmentOverview**](docs/DefaultApi.md#getschooldepartmentoverview) | **GET** /api/v1/schools/{schoolId}/department_overview | 
*DefaultApi* | [**getSchoolGameContracts**](docs/DefaultApi.md#getschoolgamecontracts) | **GET** /api/v1/schools/{schoolId}/game_contracts | 
*DefaultApi* | [**getSchoolGroup**](docs/DefaultApi.md#getschoolgroup) | **GET** /api/v1/school_groups/{schoolGroupId} | 
*DefaultApi* | [**getSchoolGroupAdminCompensation**](docs/DefaultApi.md#getschoolgroupadmincompensation) | **GET** /api/v1/school_groups/{schoolGroupId}/admin_compensation | 
*DefaultApi* | [**getSchoolGroupCashflowStats**](docs/DefaultApi.md#getschoolgroupcashflowstats) | **GET** /api/v1/school_groups/{schoolGroupId}/cashflow_stats | 
*DefaultApi* | [**getSchoolGroupDepartmentStaff**](docs/DefaultApi.md#getschoolgroupdepartmentstaff) | **GET** /api/v1/school_groups/{schoolGroupId}/department_staff | 
*DefaultApi* | [**getSchoolGroupDirectorsCup**](docs/DefaultApi.md#getschoolgroupdirectorscup) | **GET** /api/v1/school_groups/{schoolGroupId}/directors_cup | 
*DefaultApi* | [**getSchoolGroupPositionStats**](docs/DefaultApi.md#getschoolgrouppositionstats) | **GET** /api/v1/school_groups/{schoolGroupId}/position_stats | 
*DefaultApi* | [**getSchoolGroupSportCompensation**](docs/DefaultApi.md#getschoolgroupsportcompensation) | **GET** /api/v1/school_groups/{schoolGroupId}/sport_compensation | 
*DefaultApi* | [**getSchoolGroups**](docs/DefaultApi.md#getschoolgroups) | **GET** /api/v1/school_groups | 
*DefaultApi* | [**getSchoolGroupsAvailableSchools**](docs/DefaultApi.md#getschoolgroupsavailableschools) | **GET** /api/v1/school_groups/available_schools | 
*DefaultApi* | [**getSchools**](docs/DefaultApi.md#getschools) | **GET** /api/v1/schools | 
*DefaultApi* | [**getSchoolsAlmaMater**](docs/DefaultApi.md#getschoolsalmamater) | **GET** /api/v1/schools/alma_mater | 
*DefaultApi* | [**getSchoolsCount**](docs/DefaultApi.md#getschoolscount) | **GET** /api/v1/schools/count | 
*DefaultApi* | [**getSeason**](docs/DefaultApi.md#getseason) | **GET** /api/v1/seasons/{seasonId} | 
*DefaultApi* | [**getSeasons**](docs/DefaultApi.md#getseasons) | **GET** /api/v1/seasons | 
*DefaultApi* | [**getSimilarCoaches**](docs/DefaultApi.md#getsimilarcoaches) | **GET** /api/v1/coaches/{coachId}/similar_coaches | 
*DefaultApi* | [**getSport**](docs/DefaultApi.md#getsport) | **GET** /api/v1/sports/{sportId} | 
*DefaultApi* | [**getSports**](docs/DefaultApi.md#getsports) | **GET** /api/v1/sports | 
*DefaultApi* | [**getSubdivision**](docs/DefaultApi.md#getsubdivision) | **GET** /api/v1/subdivisions/{subdivisionId} | 
*DefaultApi* | [**getSubdivisionAdminCompensation**](docs/DefaultApi.md#getsubdivisionadmincompensation) | **GET** /api/v1/subdivisions/{subdivisionId}/admin_compensation | 
*DefaultApi* | [**getSubdivisionCashflowStats**](docs/DefaultApi.md#getsubdivisioncashflowstats) | **GET** /api/v1/subdivisions/{subdivisionId}/cashflow_stats | 
*DefaultApi* | [**getSubdivisionDepartmentStaff**](docs/DefaultApi.md#getsubdivisiondepartmentstaff) | **GET** /api/v1/subdivisions/{subdivisionId}/department_staff | 
*DefaultApi* | [**getSubdivisionDirectorsCup**](docs/DefaultApi.md#getsubdivisiondirectorscup) | **GET** /api/v1/subdivisions/{subdivisionId}/directors_cup | 
*DefaultApi* | [**getSubdivisionPositionStats**](docs/DefaultApi.md#getsubdivisionpositionstats) | **GET** /api/v1/subdivisions/{subdivisionId}/position_stats | 
*DefaultApi* | [**getSubdivisionSportCompensation**](docs/DefaultApi.md#getsubdivisionsportcompensation) | **GET** /api/v1/subdivisions/{subdivisionId}/sport_compensation | 
*DefaultApi* | [**getSubdivisions**](docs/DefaultApi.md#getsubdivisions) | **GET** /api/v1/subdivisions | 
*DefaultApi* | [**getSubscription**](docs/DefaultApi.md#getsubscription) | **GET** /api/v1/subscriptions/{subscriptionId} | 
*DefaultApi* | [**getSubscriptionAcceptance**](docs/DefaultApi.md#getsubscriptionacceptance) | **GET** /api/v1/subscription_acceptances/{subscriptionAcceptanceId} | 
*DefaultApi* | [**getSubscriptionChangeHistory**](docs/DefaultApi.md#getsubscriptionchangehistory) | **GET** /api/v1/subscriptions/{subscriptionId}/change_history | 
*DefaultApi* | [**getSubscriptionTypes**](docs/DefaultApi.md#getsubscriptiontypes) | **GET** /api/v1/subscription_types | 
*DefaultApi* | [**getSubscriptions**](docs/DefaultApi.md#getsubscriptions) | **GET** /api/v1/subscriptions | 
*DefaultApi* | [**getSystemSettings**](docs/DefaultApi.md#getsystemsettings) | **GET** /api/v1/system_setting | 
*DefaultApi* | [**getTeamScheduleDetail**](docs/DefaultApi.md#getteamscheduledetail) | **GET** /api/v1/team_schedule_details/{sport_name}/{school_id} | 
*DefaultApi* | [**getTeamScheduleDetailCoaches**](docs/DefaultApi.md#getteamscheduledetailcoaches) | **GET** /api/v1/team_schedule_details/{sport_name}/{school_id}/coaches | 
*DefaultApi* | [**getTeamScheduleDetailGamePosts**](docs/DefaultApi.md#getteamscheduledetailgameposts) | **GET** /api/v1/team_schedule_details/{sport_name}/{school_id}/game_posts | 
*DefaultApi* | [**getTeamScheduleDetailPlayerData**](docs/DefaultApi.md#getteamscheduledetailplayerdata) | **GET** /api/v1/team_schedule_details/{sport_name}/{school_id}/player_data | 
*DefaultApi* | [**getTeamScheduleDetailSchedule**](docs/DefaultApi.md#getteamscheduledetailschedule) | **GET** /api/v1/team_schedule_details/{sport_name}/{school_id}/schedule | 
*DefaultApi* | [**getTeamScheduleDetailScheduleOverlap**](docs/DefaultApi.md#getteamscheduledetailscheduleoverlap) | **GET** /api/v1/team_schedule_details/{sport_name}/{school_id}/schedule_overlap | 
*DefaultApi* | [**getTeamScheduleFavorites**](docs/DefaultApi.md#getteamschedulefavorites) | **GET** /api/v1/team_schedule_favorites | 
*DefaultApi* | [**getTeamScheduleNote**](docs/DefaultApi.md#getteamschedulenote) | **GET** /api/v1/team_schedule_notes/{fil_team_id} | 
*DefaultApi* | [**getTeamScheduleSearches**](docs/DefaultApi.md#getteamschedulesearches) | **GET** /api/v1/team_schedule_searches | 
*DefaultApi* | [**getTeamSeasonResults**](docs/DefaultApi.md#getteamseasonresults) | **GET** /api/v1/team_season_results | 
*DefaultApi* | [**getTimeZones**](docs/DefaultApi.md#gettimezones) | **GET** /api/v1/time_zones | 
*DefaultApi* | [**getTournamentRounds**](docs/DefaultApi.md#gettournamentrounds) | **GET** /api/v1/tournament_rounds | 
*DefaultApi* | [**getUpload**](docs/DefaultApi.md#getupload) | **GET** /api/v1/uploads/{uploadId} | 
*DefaultApi* | [**getUploadFile**](docs/DefaultApi.md#getuploadfile) | **GET** /api/v1/uploads/{uploadId}/file | 
*DefaultApi* | [**getUploads**](docs/DefaultApi.md#getuploads) | **GET** /api/v1/uploads | 
*DefaultApi* | [**getUser**](docs/DefaultApi.md#getuser) | **GET** /api/v1/users/{userId} | 
*DefaultApi* | [**getUserActivitySummaries**](docs/DefaultApi.md#getuseractivitysummaries) | **GET** /api/v1/user_activity_summaries | 
*DefaultApi* | [**getUserActivitySummary**](docs/DefaultApi.md#getuseractivitysummary) | **GET** /api/v1/user_activity_summaries/{user_activity_summaryId} | 
*DefaultApi* | [**getUserRequest**](docs/DefaultApi.md#getuserrequest) | **GET** /api/v1/user_requests/{user_requestId} | 
*DefaultApi* | [**getUserRequests**](docs/DefaultApi.md#getuserrequests) | **GET** /api/v1/user_requests | 
*DefaultApi* | [**getUsers**](docs/DefaultApi.md#getusers) | **GET** /api/v1/users | 
*DefaultApi* | [**getVendor**](docs/DefaultApi.md#getvendor) | **GET** /api/v1/vendors/{vendorId} | 
*DefaultApi* | [**getVendors**](docs/DefaultApi.md#getvendors) | **GET** /api/v1/vendors | 
*DefaultApi* | [**getWireChanges**](docs/DefaultApi.md#getwirechanges) | **GET** /api/v1/wire_changes | 
*DefaultApi* | [**hideAdminDeskReport**](docs/DefaultApi.md#hideadmindeskreportoperation) | **POST** /api/v1/admin/desk_reports/{uuid}/hide | 
*DefaultApi* | [**listAdminArchiveTransferRequests**](docs/DefaultApi.md#listadminarchivetransferrequests) | **GET** /api/v1/admin/archive_transfer_requests | 
*DefaultApi* | [**listAdminCoachAprUploadJobs**](docs/DefaultApi.md#listadmincoachapruploadjobs) | **GET** /api/v1/admin/coaches/coach_apr_upload | 
*DefaultApi* | [**listAdminCoachContracts**](docs/DefaultApi.md#listadmincoachcontracts) | **GET** /api/v1/admin/coach_contracts | 
*DefaultApi* | [**listAdminCoachContractsOutsideIncome**](docs/DefaultApi.md#listadmincoachcontractsoutsideincome) | **GET** /api/v1/admin/coach_contracts/outside_income | 
*DefaultApi* | [**listAdminCoachContractsQc**](docs/DefaultApi.md#listadmincoachcontractsqc) | **GET** /api/v1/admin/coach_contracts/qc | 
*DefaultApi* | [**listAdminCoachMassUpdateJobs**](docs/DefaultApi.md#listadmincoachmassupdatejobs) | **GET** /api/v1/admin/coaches/mass_update | 
*DefaultApi* | [**listAdminCoachMergeLogs**](docs/DefaultApi.md#listadmincoachmergelogs) | **GET** /api/v1/admin/coach_merge_logs | 
*DefaultApi* | [**listAdminCoachUploadJobs**](docs/DefaultApi.md#listadmincoachuploadjobs) | **GET** /api/v1/admin/coaches/upload | 
*DefaultApi* | [**listAdminCoaches**](docs/DefaultApi.md#listadmincoaches) | **GET** /api/v1/admin/coaches | 
*DefaultApi* | [**listAdminCompensationChangeHistory**](docs/DefaultApi.md#listadmincompensationchangehistory) | **GET** /api/v1/admin/compensations/change_history | 
*DefaultApi* | [**listAdminCompensations**](docs/DefaultApi.md#listadmincompensations) | **GET** /api/v1/admin/compensations | 
*DefaultApi* | [**listAdminConferenceSchoolsDirectory**](docs/DefaultApi.md#listadminconferenceschoolsdirectory) | **GET** /api/v1/admin/conferences/schools | 
*DefaultApi* | [**listAdminConferences**](docs/DefaultApi.md#listadminconferences) | **GET** /api/v1/admin/conferences | 
*DefaultApi* | [**listAdminConferenceships**](docs/DefaultApi.md#listadminconferenceships) | **GET** /api/v1/admin/conferenceships | 
*DefaultApi* | [**listAdminConferenceshipsAvailableConferences**](docs/DefaultApi.md#listadminconferenceshipsavailableconferences) | **GET** /api/v1/admin/conferenceships/available_conferences | 
*DefaultApi* | [**listAdminConferenceshipsAvailableSchools**](docs/DefaultApi.md#listadminconferenceshipsavailableschools) | **GET** /api/v1/admin/conferenceships/available_schools | 
*DefaultApi* | [**listAdminConferenceshipsAvailableSports**](docs/DefaultApi.md#listadminconferenceshipsavailablesports) | **GET** /api/v1/admin/conferenceships/available_sports | 
*DefaultApi* | [**listAdminContactEligibleCoaches**](docs/DefaultApi.md#listadmincontacteligiblecoaches) | **GET** /api/v1/admin/contacts/eligible_coaches | 
*DefaultApi* | [**listAdminContacts**](docs/DefaultApi.md#listadmincontacts) | **GET** /api/v1/admin/contacts | 
*DefaultApi* | [**listAdminContractRequestSearches**](docs/DefaultApi.md#listadmincontractrequestsearches) | **GET** /api/v1/admin/contract_request_searches | 
*DefaultApi* | [**listAdminContracts**](docs/DefaultApi.md#listadmincontracts) | **GET** /api/v1/admin/contracts | 
*DefaultApi* | [**listAdminDealStatuses**](docs/DefaultApi.md#listadmindealstatuses) | **GET** /api/v1/admin/deal_statuses | 
*DefaultApi* | [**listAdminDeals**](docs/DefaultApi.md#listadmindeals) | **GET** /api/v1/admin/deals | 
*DefaultApi* | [**listAdminFavorites**](docs/DefaultApi.md#listadminfavorites) | **GET** /api/v1/admin/favorites | 
*DefaultApi* | [**listAdminFilteredGameContracts**](docs/DefaultApi.md#listadminfilteredgamecontracts) | **GET** /api/v1/admin/schools/{school_id}/games/filtered_game_contracts | 
*DefaultApi* | [**listAdminFinancialStats**](docs/DefaultApi.md#listadminfinancialstats) | **GET** /api/v1/admin/financial_stats | 
*DefaultApi* | [**listAdminFinancialsQc**](docs/DefaultApi.md#listadminfinancialsqc) | **GET** /api/v1/admin/financials_qc | 
*DefaultApi* | [**listAdminFoiaContacts**](docs/DefaultApi.md#listadminfoiacontacts) | **GET** /api/v1/admin/foia_contacts | 
*DefaultApi* | [**listAdminFoiaContactsAvailableSchools**](docs/DefaultApi.md#listadminfoiacontactsavailableschools) | **GET** /api/v1/admin/foia_contacts/available_schools | 
*DefaultApi* | [**listAdminFoiaLabels**](docs/DefaultApi.md#listadminfoialabels) | **GET** /api/v1/admin/foia_labels | 
*DefaultApi* | [**listAdminFoiaRequestBuilderJobs**](docs/DefaultApi.md#listadminfoiarequestbuilderjobs) | **GET** /api/v1/admin/foia_request_builder/jobs | 
*DefaultApi* | [**listAdminFoiaRequestBuilderLogs**](docs/DefaultApi.md#listadminfoiarequestbuilderlogs) | **GET** /api/v1/admin/foia_request_builder_logs | 
*DefaultApi* | [**listAdminFoiaRequestDetails**](docs/DefaultApi.md#listadminfoiarequestdetails) | **GET** /api/v1/admin/foia_requests/details | 
*DefaultApi* | [**listAdminFoiaRequestFollowUpReport**](docs/DefaultApi.md#listadminfoiarequestfollowupreport) | **GET** /api/v1/admin/foia_requests/follow_up_report | 
*DefaultApi* | [**listAdminFoiaRequestSchools**](docs/DefaultApi.md#listadminfoiarequestschools) | **GET** /api/v1/admin/foia_requests/schools | 
*DefaultApi* | [**listAdminFoiaRequests**](docs/DefaultApi.md#listadminfoiarequests) | **GET** /api/v1/admin/foia_requests | 
*DefaultApi* | [**listAdminGameContracts**](docs/DefaultApi.md#listadmingamecontracts) | **GET** /api/v1/admin/game_contracts | 
*DefaultApi* | [**listAdminIncomeReports**](docs/DefaultApi.md#listadminincomereports) | **GET** /api/v1/admin/income_reports | 
*DefaultApi* | [**listAdminNotes**](docs/DefaultApi.md#listadminnotes) | **GET** /api/v1/admin/notes | 
*DefaultApi* | [**listAdminPlayerStats**](docs/DefaultApi.md#listadminplayerstats) | **GET** /api/v1/admin/player_stats | 
*DefaultApi* | [**listAdminPlayers**](docs/DefaultApi.md#listadminplayers) | **GET** /api/v1/admin/players | 
*DefaultApi* | [**listAdminPositionTypes**](docs/DefaultApi.md#listadminpositiontypes) | **GET** /api/v1/admin/position_types | 
*DefaultApi* | [**listAdminPositions**](docs/DefaultApi.md#listadminpositions) | **GET** /api/v1/admin/positions | 
*DefaultApi* | [**listAdminRankings**](docs/DefaultApi.md#listadminrankings) | **GET** /api/v1/admin/rankings | 
*DefaultApi* | [**listAdminRawContractsBetweenSchools**](docs/DefaultApi.md#listadminrawcontractsbetweenschools) | **GET** /api/v1/admin/raw_contracts/game_contracts_between_schools | 
*DefaultApi* | [**listAdminRequestedItems**](docs/DefaultApi.md#listadminrequesteditems) | **GET** /api/v1/admin/requested_items | 
*DefaultApi* | [**listAdminSchoolDeals**](docs/DefaultApi.md#listadminschooldeals) | **GET** /api/v1/admin/schools/{school_id}/deals | 
*DefaultApi* | [**listAdminSchoolGameCounts**](docs/DefaultApi.md#listadminschoolgamecounts) | **GET** /api/v1/admin/schools/game_counts | 
*DefaultApi* | [**listAdminSchoolGames**](docs/DefaultApi.md#listadminschoolgames) | **GET** /api/v1/admin/schools/{school_id}/games | 
*DefaultApi* | [**listAdminSchoolGroups**](docs/DefaultApi.md#listadminschoolgroups) | **GET** /api/v1/admin/school_groups | 
*DefaultApi* | [**listAdminSchoolGroupsAvailableSchools**](docs/DefaultApi.md#listadminschoolgroupsavailableschools) | **GET** /api/v1/admin/school_groups/available_schools | 
*DefaultApi* | [**listAdminSchoolLogosQc**](docs/DefaultApi.md#listadminschoollogosqc) | **GET** /api/v1/admin/schools/school_logos_qc | 
*DefaultApi* | [**listAdminSchoolNames**](docs/DefaultApi.md#listadminschoolnames) | **GET** /api/v1/admin/school_names | 
*DefaultApi* | [**listAdminSchoolNamesAvailableSchools**](docs/DefaultApi.md#listadminschoolnamesavailableschools) | **GET** /api/v1/admin/school_names/available_schools | 
*DefaultApi* | [**listAdminSchoolUploads**](docs/DefaultApi.md#listadminschooluploads) | **GET** /api/v1/admin/school_uploads | 
*DefaultApi* | [**listAdminSchools**](docs/DefaultApi.md#listadminschools) | **GET** /api/v1/admin/schools | 
*DefaultApi* | [**listAdminScraperJobs**](docs/DefaultApi.md#listadminscraperjobs) | **GET** /api/v1/admin/scrapers/jobs | 
*DefaultApi* | [**listAdminScrapers**](docs/DefaultApi.md#listadminscrapers) | **GET** /api/v1/admin/scrapers | 
*DefaultApi* | [**listAdminSeasonStatsEditor**](docs/DefaultApi.md#listadminseasonstatseditor) | **GET** /api/v1/admin/season_stats_editor | 
*DefaultApi* | [**listAdminSportCashflows**](docs/DefaultApi.md#listadminsportcashflows) | **GET** /api/v1/admin/sports/{id}/cashflows | 
*DefaultApi* | [**listAdminSportPositions**](docs/DefaultApi.md#listadminsportpositions) | **GET** /api/v1/admin/sports/{id}/positions | 
*DefaultApi* | [**listAdminSports**](docs/DefaultApi.md#listadminsports) | **GET** /api/v1/admin/sports | 
*DefaultApi* | [**listAdminSubdivisionMemberships**](docs/DefaultApi.md#listadminsubdivisionmemberships) | **GET** /api/v1/admin/subdivision_memberships | 
*DefaultApi* | [**listAdminTerminationAgreements**](docs/DefaultApi.md#listadminterminationagreements) | **GET** /api/v1/admin/termination_agreements | 
*DefaultApi* | [**listAdminUploads**](docs/DefaultApi.md#listadminuploads) | **GET** /api/v1/admin/uploads | 
*DefaultApi* | [**listAdminUserAccountOptions**](docs/DefaultApi.md#listadminuseraccountoptions) | **GET** /api/v1/admin/users/account_options | 
*DefaultApi* | [**listAdminUserCoachOptions**](docs/DefaultApi.md#listadminusercoachoptions) | **GET** /api/v1/admin/users/coach_options | 
*DefaultApi* | [**listAdminUserRoleOptions**](docs/DefaultApi.md#listadminuserroleoptions) | **GET** /api/v1/admin/users/role_options | 
*DefaultApi* | [**listAdminUserSportOptions**](docs/DefaultApi.md#listadminusersportoptions) | **GET** /api/v1/admin/users/sport_options | 
*DefaultApi* | [**listAdminUsers**](docs/DefaultApi.md#listadminusers) | **GET** /api/v1/admin/users | 
*DefaultApi* | [**listAdminVendorContracts**](docs/DefaultApi.md#listadminvendorcontracts) | **GET** /api/v1/admin/vendor_contracts | 
*DefaultApi* | [**listAdminVendorDeals**](docs/DefaultApi.md#listadminvendordeals) | **GET** /api/v1/admin/vendors/{vendor_id}/deals | 
*DefaultApi* | [**listAdminVendors**](docs/DefaultApi.md#listadminvendors) | **GET** /api/v1/admin/vendors | 
*DefaultApi* | [**listAdminYoutubeVideos**](docs/DefaultApi.md#listadminyoutubevideos) | **GET** /api/v1/admin/youtube_videos | 
*DefaultApi* | [**listDealVerifications**](docs/DefaultApi.md#listdealverifications) | **GET** /api/v1/deal_verifications | List verification events across deals
*DefaultApi* | [**listNotes**](docs/DefaultApi.md#listnotes) | **GET** /api/v1/notes/list | 
*DefaultApi* | [**markAdminFoiaRequestProcessedFollowup**](docs/DefaultApi.md#markadminfoiarequestprocessedfollowup) | **PATCH** /api/v1/admin/foia_requests/{id}/mark_processed_followup | 
*DefaultApi* | [**markPaidAdminInvoice**](docs/DefaultApi.md#markpaidadmininvoice) | **POST** /api/v1/admin/invoices/{invoiceId}/mark_paid | 
*DefaultApi* | [**massCopyAdminPositions**](docs/DefaultApi.md#masscopyadminpositions) | **PATCH** /api/v1/admin/positions/mass_copy | 
*DefaultApi* | [**massCreateAdminPositions**](docs/DefaultApi.md#masscreateadminpositions) | **POST** /api/v1/admin/positions/mass_create | 
*DefaultApi* | [**massDepartAdminPositions**](docs/DefaultApi.md#massdepartadminpositions) | **PATCH** /api/v1/admin/positions/mass_depart | 
*DefaultApi* | [**massUpdateAdminCompensations**](docs/DefaultApi.md#massupdateadmincompensationsoperation) | **POST** /api/v1/admin/compensations/mass_update | 
*DefaultApi* | [**massUpdateAdminPositions**](docs/DefaultApi.md#massupdateadminpositions) | **POST** /api/v1/admin/positions/mass_update | 
*DefaultApi* | [**massUpdateAdminRequestedItems**](docs/DefaultApi.md#massupdateadminrequesteditemsoperation) | **PATCH** /api/v1/admin/requested_items/mass_update | 
*DefaultApi* | [**mergeCoach**](docs/DefaultApi.md#mergecoachoperation) | **POST** /api/v1/coaches/{coachId}/merge | 
*DefaultApi* | [**newAdminPlayerStats**](docs/DefaultApi.md#newadminplayerstats) | **GET** /api/v1/admin/player_stats/new | 
*DefaultApi* | [**newAdminPositionType**](docs/DefaultApi.md#newadminpositiontype) | **GET** /api/v1/admin/position_types/new | 
*DefaultApi* | [**newAdminSport**](docs/DefaultApi.md#newadminsport) | **GET** /api/v1/admin/sports/new | 
*DefaultApi* | [**patchSeason**](docs/DefaultApi.md#patchseason) | **PATCH** /api/v1/seasons/{seasonId} | 
*DefaultApi* | [**positionTypesForGroupsAdminSports**](docs/DefaultApi.md#positiontypesforgroupsadminsportsoperation) | **POST** /api/v1/admin/sports/position_types_for_groups | 
*DefaultApi* | [**prefillAdminInvoice**](docs/DefaultApi.md#prefilladmininvoice) | **GET** /api/v1/admin/invoices/prefill | 
*DefaultApi* | [**previewAdminCoachContracts**](docs/DefaultApi.md#previewadmincoachcontracts) | **POST** /api/v1/admin/coach_contracts/preview | 
*DefaultApi* | [**previewAdminCoachMergeLog**](docs/DefaultApi.md#previewadmincoachmergelog) | **GET** /api/v1/admin/coach_merge_logs/preview | 
*DefaultApi* | [**publishAdminDeskReport**](docs/DefaultApi.md#publishadmindeskreportoperation) | **POST** /api/v1/admin/desk_reports/{uuid}/publish | 
*DefaultApi* | [**putPostseasonResult**](docs/DefaultApi.md#putpostseasonresult) | **PUT** /api/v1/postseason_results | 
*DefaultApi* | [**queueAdminPlayerStatsExport**](docs/DefaultApi.md#queueadminplayerstatsexport) | **POST** /api/v1/admin/player_stats/export | 
*DefaultApi* | [**recalculateAdminSystemSettingLatestSalaries**](docs/DefaultApi.md#recalculateadminsystemsettinglatestsalaries) | **POST** /api/v1/admin/system_setting/latest_salary_recalculation | 
*DefaultApi* | [**refreshAdminSystemSettingSeasonCache**](docs/DefaultApi.md#refreshadminsystemsettingseasoncache) | **POST** /api/v1/admin/system_setting/season_cache_refresh | 
*DefaultApi* | [**regenerateRawContractPdf**](docs/DefaultApi.md#regeneraterawcontractpdf) | **POST** /api/v1/raw_contracts/{raw_contractId}/regenerate_pdf | 
*DefaultApi* | [**removeAdminConferenceSchool**](docs/DefaultApi.md#removeadminconferenceschool) | **DELETE** /api/v1/admin/conferences/{id}/remove_school | 
*DefaultApi* | [**removeAdminUserIntercollegiateAuthorization**](docs/DefaultApi.md#removeadminuserintercollegiateauthorization) | **DELETE** /api/v1/admin/users/{id}/remove_intercollegiate_authorization | 
*DefaultApi* | [**replacePendingRequestedItemRiNote**](docs/DefaultApi.md#replacependingrequesteditemrinoteoperation) | **PATCH** /api/v1/requested_items/{requestedItemId}/ri_note/replace_pending | 
*DefaultApi* | [**resolveFrsExport**](docs/DefaultApi.md#resolvefrsexport) | **POST** /api/v1/frs_exports/resolve | 
*DefaultApi* | [**restoreAdminDeskReport**](docs/DefaultApi.md#restoreadmindeskreport) | **POST** /api/v1/admin/desk_reports/{uuid}/restore | 
*DefaultApi* | [**retryFrsExport**](docs/DefaultApi.md#retryfrsexport) | **POST** /api/v1/frs_exports/{frsExportId}/retry | 
*DefaultApi* | [**revokeContractVerification**](docs/DefaultApi.md#revokecontractverification) | **POST** /api/v1/raw_contracts/{raw_contractId}/verifications/revoke | Revoke verified seasons (append a revocation event)
*DefaultApi* | [**revokeDealVerification**](docs/DefaultApi.md#revokedealverification) | **POST** /api/v1/deals/{dealId}/verifications/revoke | Revoke a deal\&#39;s verification (append a revocation event)
*DefaultApi* | [**runAdminScraper**](docs/DefaultApi.md#runadminscraperoperation) | **POST** /api/v1/admin/scrapers/{id}/run | 
*DefaultApi* | [**searchCoaches**](docs/DefaultApi.md#searchcoaches) | **POST** /api/v1/coaches/search | 
*DefaultApi* | [**sendAdminInvoice**](docs/DefaultApi.md#sendadmininvoiceoperation) | **POST** /api/v1/admin/invoices/{invoiceId}/send | 
*DefaultApi* | [**sendConfirmEmailAdminUser**](docs/DefaultApi.md#sendconfirmemailadminuser) | **POST** /api/v1/admin/users/{id}/send_confirm_email | 
*DefaultApi* | [**sendOtpCode**](docs/DefaultApi.md#sendotpcode) | **POST** /api/v1/otp/send_code | 
*DefaultApi* | [**showAdminDeal**](docs/DefaultApi.md#showadmindeal) | **GET** /api/v1/admin/deals/{id} | 
*DefaultApi* | [**showAdminSchoolDeal**](docs/DefaultApi.md#showadminschooldeal) | **GET** /api/v1/admin/schools/{school_id}/deals/{id} | 
*DefaultApi* | [**showAdminVendorDeal**](docs/DefaultApi.md#showadminvendordeal) | **GET** /api/v1/admin/vendors/{vendor_id}/deals/{id} | 
*DefaultApi* | [**suspendAdminUser**](docs/DefaultApi.md#suspendadminuser) | **PUT** /api/v1/admin/users/{id}/suspend | 
*DefaultApi* | [**toggleDepartingAdminPosition**](docs/DefaultApi.md#toggledepartingadminposition) | **PATCH** /api/v1/admin/positions/{id}/toggle_departing | 
*DefaultApi* | [**unarchiveAdminFoiaLabels**](docs/DefaultApi.md#unarchiveadminfoialabels) | **POST** /api/v1/admin/foia_labels/{id}/unarchive | 
*DefaultApi* | [**unstractRawContractPdfText**](docs/DefaultApi.md#unstractrawcontractpdftextoperation) | **POST** /api/v1/raw_contracts/{raw_contractId}/unstract_pdf_text | 
*DefaultApi* | [**unsuspendAdminUser**](docs/DefaultApi.md#unsuspendadminuser) | **PUT** /api/v1/admin/users/{id}/unsuspend | 
*DefaultApi* | [**updateAccountUser**](docs/DefaultApi.md#updateaccountuseroperation) | **PATCH** /api/v1/account_users/{accountUserId} | 
*DefaultApi* | [**updateAccountUserActivation**](docs/DefaultApi.md#updateaccountuseractivationoperation) | **PATCH** /api/v1/account_user_activation | 
*DefaultApi* | [**updateAdminAvatars**](docs/DefaultApi.md#updateadminavatars) | **PATCH** /api/v1/admin/avatars/{id} | 
*DefaultApi* | [**updateAdminCoach**](docs/DefaultApi.md#updateadmincoach) | **PATCH** /api/v1/admin/coaches/{id} | 
*DefaultApi* | [**updateAdminConferences**](docs/DefaultApi.md#updateadminconferencesoperation) | **PATCH** /api/v1/admin/conferences/{id} | 
*DefaultApi* | [**updateAdminConferenceships**](docs/DefaultApi.md#updateadminconferenceshipsoperation) | **PATCH** /api/v1/admin/conferenceships/{id} | 
*DefaultApi* | [**updateAdminContact**](docs/DefaultApi.md#updateadmincontact) | **PATCH** /api/v1/admin/contacts/{id} | 
*DefaultApi* | [**updateAdminContract**](docs/DefaultApi.md#updateadmincontract) | **PATCH** /api/v1/admin/contracts/{id} | 
*DefaultApi* | [**updateAdminDeal**](docs/DefaultApi.md#updateadmindealoperation) | **PATCH** /api/v1/admin/deals/{id} | 
*DefaultApi* | [**updateAdminDealStatus**](docs/DefaultApi.md#updateadmindealstatusoperation) | **PATCH** /api/v1/admin/deal_statuses/{id} | 
*DefaultApi* | [**updateAdminDeskReport**](docs/DefaultApi.md#updateadmindeskreport) | **PATCH** /api/v1/admin/desk_reports/{uuid} | 
*DefaultApi* | [**updateAdminDeskRequest**](docs/DefaultApi.md#updateadmindeskrequestoperation) | **PATCH** /api/v1/admin/desk_requests/{uuid} | 
*DefaultApi* | [**updateAdminFavorites**](docs/DefaultApi.md#updateadminfavoritesoperation) | **PATCH** /api/v1/admin/favorites/{id} | 
*DefaultApi* | [**updateAdminFoiaContacts**](docs/DefaultApi.md#updateadminfoiacontacts) | **PATCH** /api/v1/admin/foia_contacts/{id} | 
*DefaultApi* | [**updateAdminFoiaLabels**](docs/DefaultApi.md#updateadminfoialabels) | **PATCH** /api/v1/admin/foia_labels/{id} | 
*DefaultApi* | [**updateAdminFoiaRequestBuilderCompensations**](docs/DefaultApi.md#updateadminfoiarequestbuildercompensations) | **POST** /api/v1/admin/foia_request_builder/update_compensations_to_requested | 
*DefaultApi* | [**updateAdminFoiaRequestBuilderSentDates**](docs/DefaultApi.md#updateadminfoiarequestbuildersentdates) | **POST** /api/v1/admin/foia_request_builder/update_sent_dates | 
*DefaultApi* | [**updateAdminFoiaRequestCoaches**](docs/DefaultApi.md#updateadminfoiarequestcoachesoperation) | **PATCH** /api/v1/admin/foia_requests/{id}/coaches | 
*DefaultApi* | [**updateAdminFoiaRequestFinancials**](docs/DefaultApi.md#updateadminfoiarequestfinancialsoperation) | **PATCH** /api/v1/admin/foia_requests/{id}/financials | 
*DefaultApi* | [**updateAdminFoiaRequestGames**](docs/DefaultApi.md#updateadminfoiarequestgamesoperation) | **PATCH** /api/v1/admin/foia_requests/{id}/games | 
*DefaultApi* | [**updateAdminFoiaRequests**](docs/DefaultApi.md#updateadminfoiarequests) | **PATCH** /api/v1/admin/foia_requests/{id} | 
*DefaultApi* | [**updateAdminGameContract**](docs/DefaultApi.md#updateadmingamecontract) | **PATCH** /api/v1/admin/game_contracts/{id} | 
*DefaultApi* | [**updateAdminIncomeReport**](docs/DefaultApi.md#updateadminincomereport) | **PATCH** /api/v1/admin/income_reports/{id} | 
*DefaultApi* | [**updateAdminInvoice**](docs/DefaultApi.md#updateadmininvoice) | **PATCH** /api/v1/admin/invoices/{invoiceId} | 
*DefaultApi* | [**updateAdminNote**](docs/DefaultApi.md#updateadminnoteoperation) | **PATCH** /api/v1/admin/notes/{id} | 
*DefaultApi* | [**updateAdminPlayer**](docs/DefaultApi.md#updateadminplayer) | **PATCH** /api/v1/admin/players/{id} | 
*DefaultApi* | [**updateAdminPlayerStats**](docs/DefaultApi.md#updateadminplayerstats) | **PATCH** /api/v1/admin/player_stats/{id} | 
*DefaultApi* | [**updateAdminPosition**](docs/DefaultApi.md#updateadminposition) | **PATCH** /api/v1/admin/positions/{id} | 
*DefaultApi* | [**updateAdminPositionTypes**](docs/DefaultApi.md#updateadminpositiontypes) | **PATCH** /api/v1/admin/position_types/{id} | 
*DefaultApi* | [**updateAdminRankings**](docs/DefaultApi.md#updateadminrankingsoperation) | **POST** /api/v1/admin/rankings | 
*DefaultApi* | [**updateAdminRequestedItem**](docs/DefaultApi.md#updateadminrequesteditemoperation) | **PATCH** /api/v1/admin/requested_items/{id} | 
*DefaultApi* | [**updateAdminRequestedItemRiNote**](docs/DefaultApi.md#updateadminrequesteditemrinote) | **PATCH** /api/v1/admin/requested_items/{requested_item_id}/ri_note | 
*DefaultApi* | [**updateAdminSchoolDeal**](docs/DefaultApi.md#updateadminschooldeal) | **PATCH** /api/v1/admin/schools/{school_id}/deals/{id} | 
*DefaultApi* | [**updateAdminSchoolGame**](docs/DefaultApi.md#updateadminschoolgame) | **PATCH** /api/v1/admin/schools/{school_id}/games/{id} | 
*DefaultApi* | [**updateAdminSchoolGroup**](docs/DefaultApi.md#updateadminschoolgroupoperation) | **PATCH** /api/v1/admin/school_groups/{id} | 
*DefaultApi* | [**updateAdminSchoolNames**](docs/DefaultApi.md#updateadminschoolnamesoperation) | **PATCH** /api/v1/admin/school_names/{id} | 
*DefaultApi* | [**updateAdminSchools**](docs/DefaultApi.md#updateadminschools) | **PATCH** /api/v1/admin/schools/{id} | 
*DefaultApi* | [**updateAdminSeasonStatsEditor**](docs/DefaultApi.md#updateadminseasonstatseditor) | **PATCH** /api/v1/admin/season_stats_editor/{id} | 
*DefaultApi* | [**updateAdminSport**](docs/DefaultApi.md#updateadminsport) | **PATCH** /api/v1/admin/sports/{id} | 
*DefaultApi* | [**updateAdminSystemSetting**](docs/DefaultApi.md#updateadminsystemsettingoperation) | **PATCH** /api/v1/admin/system_setting | 
*DefaultApi* | [**updateAdminTerminationAgreement**](docs/DefaultApi.md#updateadminterminationagreement) | **PATCH** /api/v1/admin/termination_agreements/{id} | 
*DefaultApi* | [**updateAdminUpload**](docs/DefaultApi.md#updateadminuploadoperation) | **PATCH** /api/v1/admin/uploads/{id} | 
*DefaultApi* | [**updateAdminUser**](docs/DefaultApi.md#updateadminuseroperation) | **PATCH** /api/v1/admin/users/{id} | 
*DefaultApi* | [**updateAdminVendorDeal**](docs/DefaultApi.md#updateadminvendordeal) | **PATCH** /api/v1/admin/vendors/{vendor_id}/deals/{id} | 
*DefaultApi* | [**updateAdminVendors**](docs/DefaultApi.md#updateadminvendorsoperation) | **PATCH** /api/v1/admin/vendors/{id} | 
*DefaultApi* | [**updateAdminYoutubeVideo**](docs/DefaultApi.md#updateadminyoutubevideo) | **PATCH** /api/v1/admin/youtube_videos/{id} | 
*DefaultApi* | [**updateCashflow**](docs/DefaultApi.md#updatecashflow) | **PUT** /api/v1/cashflows/{cashflowId} | 
*DefaultApi* | [**updateCoach**](docs/DefaultApi.md#updatecoach) | **PATCH** /api/v1/coaches/{coachId} | 
*DefaultApi* | [**updateCompensation**](docs/DefaultApi.md#updatecompensation) | **PATCH** /api/v1/compensations/{compensationId} | 
*DefaultApi* | [**updateConference**](docs/DefaultApi.md#updateconference) | **PUT** /api/v1/conferences/{conferenceId} | 
*DefaultApi* | [**updateConferenceship**](docs/DefaultApi.md#updateconferenceship) | **PUT** /api/v1/conferenceships/{conferenceshipId} | 
*DefaultApi* | [**updateDeal**](docs/DefaultApi.md#updatedealoperation) | **PATCH** /api/v1/deals/{dealId} | 
*DefaultApi* | [**updateFavorite**](docs/DefaultApi.md#updatefavoriteoperation) | **PATCH** /api/v1/favorites/{id} | 
*DefaultApi* | [**updateFavoritesCategory**](docs/DefaultApi.md#updatefavoritescategoryoperation) | **PATCH** /api/v1/favorites_categories/{id} | 
*DefaultApi* | [**updateFoiaLabel**](docs/DefaultApi.md#updatefoialabel) | **PATCH** /api/v1/foia_labels/{foiaLabelId} | 
*DefaultApi* | [**updateFoiaRequest**](docs/DefaultApi.md#updatefoiarequest) | **PATCH** /api/v1/foia_requests/{foiaRequestId} | 
*DefaultApi* | [**updateGame**](docs/DefaultApi.md#updategame) | **PATCH** /api/v1/games/{gameId} | 
*DefaultApi* | [**updateGameContract**](docs/DefaultApi.md#updategamecontract) | **PATCH** /api/v1/game_contracts/{game_contractId} | 
*DefaultApi* | [**updateGamePostSearch**](docs/DefaultApi.md#updategamepostsearchoperation) | **PATCH** /api/v1/game_post_searches/{gamePostSearchId} | 
*DefaultApi* | [**updateIncomeReport**](docs/DefaultApi.md#updateincomereport) | **PATCH** /api/v1/income_reports/{incomeReportId} | 
*DefaultApi* | [**updateJobPost**](docs/DefaultApi.md#updatejobpost) | **PATCH** /central_jobs/job_posts/{jobPostId} | Update a job post
*DefaultApi* | [**updateJobPostHumanOverride**](docs/DefaultApi.md#updatejobposthumanoverride) | **PATCH** /central_jobs/job_posts/{jobPostId}/human_override | Set the human_override_is_athletics value for one job post
*DefaultApi* | [**updateNote**](docs/DefaultApi.md#updatenoteoperation) | **PATCH** /api/v1/notes/{id} | 
*DefaultApi* | [**updatePasswordReset**](docs/DefaultApi.md#updatepasswordresetoperation) | **PUT** /api/v1/password_reset | 
*DefaultApi* | [**updatePosition**](docs/DefaultApi.md#updateposition) | **PATCH** /api/v1/positions/{positionId} | 
*DefaultApi* | [**updatePositionDeparture**](docs/DefaultApi.md#updatepositiondeparture) | **PATCH** /api/v1/positions/{positionId}/departure | 
*DefaultApi* | [**updateRequestedItem**](docs/DefaultApi.md#updaterequesteditem) | **PATCH** /api/v1/requested_items/{requestedItemId} | 
*DefaultApi* | [**updateScheduleIntent**](docs/DefaultApi.md#updatescheduleintentoperation) | **PATCH** /api/v1/schedule_intents/{scheduleIntentId} | 
*DefaultApi* | [**updateSchoolGroup**](docs/DefaultApi.md#updateschoolgroupoperation) | **PATCH** /api/v1/school_groups/{schoolGroupId} | 
*DefaultApi* | [**updateSeason**](docs/DefaultApi.md#updateseason) | **PUT** /api/v1/seasons/{seasonId} | 
*DefaultApi* | [**updateSubscription**](docs/DefaultApi.md#updatesubscriptionoperation) | **PATCH** /api/v1/subscriptions/{subscriptionId} | 
*DefaultApi* | [**updateSubscriptionAcceptance**](docs/DefaultApi.md#updatesubscriptionacceptanceoperation) | **PATCH** /api/v1/subscription_acceptances/{subscriptionAcceptanceId} | 
*DefaultApi* | [**updateTeamScheduleFavorite**](docs/DefaultApi.md#updateteamschedulefavoriteoperation) | **PATCH** /api/v1/team_schedule_favorites/{id} | 
*DefaultApi* | [**updateUser**](docs/DefaultApi.md#updateuseroperation) | **PATCH** /api/v1/users/{userId} | 
*DefaultApi* | [**updateVerifiedAdminDeal**](docs/DefaultApi.md#updateverifiedadmindealoperation) | **PATCH** /api/v1/admin/deals/{id}/update_verified | 
*DefaultApi* | [**uploadAdminPlayerStats**](docs/DefaultApi.md#uploadadminplayerstats) | **POST** /api/v1/admin/player_stats/upload | 
*DefaultApi* | [**uploadAdminPlayersCsv**](docs/DefaultApi.md#uploadadminplayerscsv) | **POST** /api/v1/admin/players/upload | 
*DefaultApi* | [**upsertEarnedIncentive**](docs/DefaultApi.md#upsertearnedincentive) | **PUT** /api/v1/earned_incentives | 
*DefaultApi* | [**upsertTeamScheduleNote**](docs/DefaultApi.md#upsertteamschedulenoteoperation) | **PUT** /api/v1/team_schedule_notes/{fil_team_id} | 
*DefaultApi* | [**upsertTeamSeasonResult**](docs/DefaultApi.md#upsertteamseasonresult) | **PUT** /api/v1/team_season_results | 
*DefaultApi* | [**userMe**](docs/DefaultApi.md#userme) | **GET** /api/v1/users/me | 
*DefaultApi* | [**validateAdminDeskReport**](docs/DefaultApi.md#validateadmindeskreportoperation) | **POST** /api/v1/admin/desk_reports/{uuid}/validate | 
*DefaultApi* | [**verifyAdminContract**](docs/DefaultApi.md#verifyadmincontract) | **PATCH** /api/v1/admin/contracts/{id}/verification | 
*DefaultApi* | [**verifyOtpCode**](docs/DefaultApi.md#verifyotpcodeoperation) | **POST** /api/v1/otp/verify | 
*DefaultApi* | [**verifyUserIntercollegiateAccess**](docs/DefaultApi.md#verifyuserintercollegiateaccess) | **GET** /api/v1/users/verify_user_intercollegiate_access | 
*DefaultApi* | [**viewInvoiceFile**](docs/DefaultApi.md#viewinvoicefile) | **GET** /api/v1/subscriptions/{subscriptionId}/invoices/{invoiceId}/view_file | 
*DefaultApi* | [**viewRawContractFile**](docs/DefaultApi.md#viewrawcontractfile) | **GET** /api/v1/raw_contracts/{raw_contractId}/view_file | 
*DefaultApi* | [**viewSubscriptionAcceptanceContract**](docs/DefaultApi.md#viewsubscriptionacceptancecontract) | **GET** /api/v1/subscription_acceptances/{subscriptionAcceptanceId}/contract | 
*FoiaInboxApi* | [**applyFoiaInbox**](docs/FoiaInboxApi.md#applyfoiainbox) | **POST** /api/v1/foia_inbox_apply | 
*FoiaInboxApi* | [**getFoiaInboxCandidates**](docs/FoiaInboxApi.md#getfoiainboxcandidates) | **GET** /api/v1/foia_inbox_candidates | 
*GameContractsApi* | [**applyGameContract**](docs/GameContractsApi.md#applygamecontract) | **POST** /api/v1/game_contracts/apply | 
*IntercollegiateApi* | [**createNewsFeeds**](docs/IntercollegiateApi.md#createnewsfeeds) | **POST** /wi_jobs/news_feeds | 
*IntercollegiateApi* | [**deleteJobPost**](docs/IntercollegiateApi.md#deletejobpost) | **DELETE** /wi_jobs/job_posts/{jobPostId} | 
*IntercollegiateApi* | [**getJobPost**](docs/IntercollegiateApi.md#getjobpost) | **GET** /wi_jobs/job_posts/{jobPostId} | 
*IntercollegiateApi* | [**getJobPostInterestLeads**](docs/IntercollegiateApi.md#getjobpostinterestleads) | **GET** /wi_jobs/job_post_interest_leads | 
*IntercollegiateApi* | [**getJobPostSalaryBenchmark**](docs/IntercollegiateApi.md#getjobpostsalarybenchmark) | **GET** /wi_jobs/job_posts/salary_benchmark | 
*IntercollegiateApi* | [**getJobPosts**](docs/IntercollegiateApi.md#getjobposts) | **GET** /wi_jobs/job_posts | 
*IntercollegiateApi* | [**getNewsFeeds**](docs/IntercollegiateApi.md#getnewsfeeds) | **GET** /wi_jobs/news_feeds | 
*IntercollegiateApi* | [**syncJobPost**](docs/IntercollegiateApi.md#syncjobpost) | **PUT** /wi_jobs/job_posts/{jobPostId}/sync | 
*MlAthleticApi* | [**healthCheck**](docs/MlAthleticApi.md#healthcheck) | **GET** /ml-athletic/health_check | 
*MlAthleticApi* | [**predict**](docs/MlAthleticApi.md#predict) | **POST** /ml-athletic/predict | 
*PendingGameContractsApi* | [**createPendingGameContract**](docs/PendingGameContractsApi.md#creatependinggamecontract) | **POST** /api/v1/pending_game_contracts | 
*PendingGameContractsApi* | [**deletePendingGameContract**](docs/PendingGameContractsApi.md#deletependinggamecontract) | **DELETE** /api/v1/pending_game_contracts/{raw_contractId} | 
*PendingGameContractsApi* | [**getPendingGameContractReceipt**](docs/PendingGameContractsApi.md#getpendinggamecontractreceipt) | **GET** /api/v1/pending_game_contracts/{raw_contractId}/receipt | 
*PendingGameContractsApi* | [**getPendingGameContracts**](docs/PendingGameContractsApi.md#getpendinggamecontracts) | **GET** /api/v1/pending_game_contracts | 
*PendingGameContractsApi* | [**publishPendingGameContract**](docs/PendingGameContractsApi.md#publishpendinggamecontractoperation) | **POST** /api/v1/pending_game_contracts/{raw_contractId}/publish | 
*RawContractsApi* | [**createRawContract**](docs/RawContractsApi.md#createrawcontract) | **POST** /api/v1/raw_contracts | 
*RawContractsApi* | [**getRawContractBuyoutInputRevision**](docs/RawContractsApi.md#getrawcontractbuyoutinputrevision) | **GET** /api/v1/raw_contracts/{raw_contractId}/buyout_inputs/revisions/{revisionId} | 
*RawContractsApi* | [**getRawContractBuyoutInputs**](docs/RawContractsApi.md#getrawcontractbuyoutinputs) | **GET** /api/v1/raw_contracts/{raw_contractId}/buyout_inputs | 
*RawContractsApi* | [**getRawContractContractTerms**](docs/RawContractsApi.md#getrawcontractcontractterms) | **GET** /api/v1/raw_contracts/{raw_contractId}/contract_terms | 
*RawContractsApi* | [**listRawContractBuyoutInputRevisions**](docs/RawContractsApi.md#listrawcontractbuyoutinputrevisions) | **GET** /api/v1/raw_contracts/{raw_contractId}/buyout_inputs/revisions | 
*RawContractsApi* | [**regenerateRawContractOcrText**](docs/RawContractsApi.md#regeneraterawcontractocrtext) | **POST** /api/v1/raw_contracts/{raw_contractId}/ocr_text/regenerate | 
*RawContractsApi* | [**replaceRawContractFile**](docs/RawContractsApi.md#replacerawcontractfile) | **PUT** /api/v1/raw_contracts/{raw_contractId}/file | 
*RawContractsApi* | [**updateRawContractBuyoutInputs**](docs/RawContractsApi.md#updaterawcontractbuyoutinputs) | **PATCH** /api/v1/raw_contracts/{raw_contractId}/buyout_inputs | 
*RawContractsApi* | [**updateRawContractContractTerms**](docs/RawContractsApi.md#updaterawcontractcontractterms) | **PATCH** /api/v1/raw_contracts/{raw_contractId}/contract_terms | 
*RawContractsApi* | [**updateRawContractSchool**](docs/RawContractsApi.md#updaterawcontractschooloperation) | **PATCH** /api/v1/raw_contracts/{raw_contractId} | 
*ReportingApi* | [**getCoachContractRequests**](docs/ReportingApi.md#getcoachcontractrequests) | **GET** /api/v1/reports/coach_contract_requests | 
*ReportingApi* | [**getCoachHistory**](docs/ReportingApi.md#getcoachhistory) | **GET** /api/v1/reports/coach_history | 
*ReportingApi* | [**getFoiaDetails**](docs/ReportingApi.md#getfoiadetails) | **GET** /api/v1/reports/foia_details | 
*ReportingApi* | [**getFoiaFollowUpReport**](docs/ReportingApi.md#getfoiafollowupreport) | **GET** /api/v1/reports/foia_follow_up_report | 
*ReportingApi* | [**getFoiaRequestFollowupHistory**](docs/ReportingApi.md#getfoiarequestfollowuphistory) | **GET** /api/v1/reports/foia_request_followup_history | 
*ReportingApi* | [**getFoiaRequestedItemStatusBreakdown**](docs/ReportingApi.md#getfoiarequesteditemstatusbreakdown) | **GET** /api/v1/reports/foia_requested_item_status_breakdown | 
*ReportingApi* | [**getFoiaRequestedItemStatusTransitions**](docs/ReportingApi.md#getfoiarequesteditemstatustransitions) | **GET** /api/v1/reports/foia_requested_item_status_transitions | 
*ReportingApi* | [**getFoiaStatusSummary**](docs/ReportingApi.md#getfoiastatussummary) | **GET** /api/v1/reports/foia_status_summary | 
*ReportingApi* | [**getInvoices**](docs/ReportingApi.md#getinvoices) | **GET** /api/v1/reports/invoices | 
*ReportingApi* | [**getReportConferenceships**](docs/ReportingApi.md#getreportconferenceships) | **GET** /api/v1/reports/conferenceships | 
*ReportingApi* | [**getReportGames**](docs/ReportingApi.md#getreportgames) | **GET** /api/v1/reports/games | 
*ReportingApi* | [**getReportSubscriptions**](docs/ReportingApi.md#getreportsubscriptions) | **GET** /api/v1/reports/subscriptions | 
*ReportingApi* | [**getSchoolContractRequests**](docs/ReportingApi.md#getschoolcontractrequests) | **GET** /api/v1/reports/school_contract_requests | 
*ReportingApi* | [**getSchoolsFinancialsQc**](docs/ReportingApi.md#getschoolsfinancialsqc) | **GET** /api/v1/financials_qc | 
*SalarySitesApi* | [**getSalarySiteAssociations**](docs/SalarySitesApi.md#getsalarysiteassociations) | **GET** /api/v1/salary_site_associations | 
*ScraperApi* | [**deleteRunningJob**](docs/ScraperApi.md#deleterunningjob) | **DELETE** /ondemand-scrapers/jobs/{job_name} | Delete a running scraper job
*ScraperApi* | [**listJobs**](docs/ScraperApi.md#listjobs) | **GET** /ondemand-scrapers/jobs | List running scraper jobs
*ScraperApi* | [**listScrapers**](docs/ScraperApi.md#listscrapers) | **GET** /ondemand-scrapers/ | List all available scrapers
*ScraperApi* | [**runScraper**](docs/ScraperApi.md#runscraper) | **POST** /ondemand-scrapers/run/{command} | Run a scraper


### Models

- [AccountBillingAddress](docs/AccountBillingAddress.md)
- [AccountDetail](docs/AccountDetail.md)
- [AccountInfo](docs/AccountInfo.md)
- [AccountInvoice](docs/AccountInvoice.md)
- [AccountSubscription](docs/AccountSubscription.md)
- [AccountSummary](docs/AccountSummary.md)
- [AccountSummaryCollection](docs/AccountSummaryCollection.md)
- [AccountUser](docs/AccountUser.md)
- [AccountUsersResponse](docs/AccountUsersResponse.md)
- [AdminArchiveTransferRequest](docs/AdminArchiveTransferRequest.md)
- [AdminArchiveTransferRequestErrors](docs/AdminArchiveTransferRequestErrors.md)
- [AdminArchiveTransferRequestRequestedBy](docs/AdminArchiveTransferRequestRequestedBy.md)
- [AdminArchiveTransferRequestResultsValue](docs/AdminArchiveTransferRequestResultsValue.md)
- [AdminArchiveTransferStatus](docs/AdminArchiveTransferStatus.md)
- [AdminArchiveTransferStatusLimits](docs/AdminArchiveTransferStatusLimits.md)
- [AdminArchiveTransferStatusWorker](docs/AdminArchiveTransferStatusWorker.md)
- [AdminArchiveTransferTable](docs/AdminArchiveTransferTable.md)
- [AdminArchiveTransferTableRun](docs/AdminArchiveTransferTableRun.md)
- [AdminArchiveTransferTableRunCounts](docs/AdminArchiveTransferTableRunCounts.md)
- [AdminArchiveTransferTableRunLeftBehindInner](docs/AdminArchiveTransferTableRunLeftBehindInner.md)
- [AdminArchiveTransferTableRunSpeed](docs/AdminArchiveTransferTableRunSpeed.md)
- [AdminAvatar](docs/AdminAvatar.md)
- [AdminCoach](docs/AdminCoach.md)
- [AdminCoachAvatar](docs/AdminCoachAvatar.md)
- [AdminCoachBlockedSections](docs/AdminCoachBlockedSections.md)
- [AdminCoachBlockedSectionsCompensations](docs/AdminCoachBlockedSectionsCompensations.md)
- [AdminCoachContractJob](docs/AdminCoachContractJob.md)
- [AdminCoachContractQc](docs/AdminCoachContractQc.md)
- [AdminCoachContractsPreview](docs/AdminCoachContractsPreview.md)
- [AdminCoachContractsQcList](docs/AdminCoachContractsQcList.md)
- [AdminCoachContractsQcListMeta](docs/AdminCoachContractsQcListMeta.md)
- [AdminCoachContractsUploadIndex](docs/AdminCoachContractsUploadIndex.md)
- [AdminCoachContractsUploadIndexMeta](docs/AdminCoachContractsUploadIndexMeta.md)
- [AdminCoachCurrentPosition](docs/AdminCoachCurrentPosition.md)
- [AdminCoachCurrentSchool](docs/AdminCoachCurrentSchool.md)
- [AdminCoachCurrentSport](docs/AdminCoachCurrentSport.md)
- [AdminCoachHometownState](docs/AdminCoachHometownState.md)
- [AdminCoachMergeLog](docs/AdminCoachMergeLog.md)
- [AdminCoachMergeLogDetail](docs/AdminCoachMergeLogDetail.md)
- [AdminCoachMergeLogDetailAllOfCoaches](docs/AdminCoachMergeLogDetailAllOfCoaches.md)
- [AdminCoachMergeLogList](docs/AdminCoachMergeLogList.md)
- [AdminCoachMergeLogListMeta](docs/AdminCoachMergeLogListMeta.md)
- [AdminCoachMergeLogListMetaFilterOptions](docs/AdminCoachMergeLogListMetaFilterOptions.md)
- [AdminCoachMergeLogPreview](docs/AdminCoachMergeLogPreview.md)
- [AdminCoachOutsideIncomeUploadIndex](docs/AdminCoachOutsideIncomeUploadIndex.md)
- [AdminCoachOutsideIncomeUploadIndexMeta](docs/AdminCoachOutsideIncomeUploadIndexMeta.md)
- [AdminCoachPositionsBySportInner](docs/AdminCoachPositionsBySportInner.md)
- [AdminCoachesList](docs/AdminCoachesList.md)
- [AdminCompensation](docs/AdminCompensation.md)
- [AdminCompensationChangeHistory](docs/AdminCompensationChangeHistory.md)
- [AdminCompensationChangeHistoryDataInner](docs/AdminCompensationChangeHistoryDataInner.md)
- [AdminCompensationChangeHistoryDataInnerChangesInner](docs/AdminCompensationChangeHistoryDataInnerChangesInner.md)
- [AdminCompensationList](docs/AdminCompensationList.md)
- [AdminCompensationListMeta](docs/AdminCompensationListMeta.md)
- [AdminCompensationListMetaCoachContractOptionsInner](docs/AdminCompensationListMetaCoachContractOptionsInner.md)
- [AdminCompensationListMetaContractStatusOptionsInner](docs/AdminCompensationListMetaContractStatusOptionsInner.md)
- [AdminCompensationListMetaContractsInner](docs/AdminCompensationListMetaContractsInner.md)
- [AdminCompensationListMetaIncomeReportsInner](docs/AdminCompensationListMetaIncomeReportsInner.md)
- [AdminCompensationSchool](docs/AdminCompensationSchool.md)
- [AdminCompensationSubdivision](docs/AdminCompensationSubdivision.md)
- [AdminConference](docs/AdminConference.md)
- [AdminConferenceDetail](docs/AdminConferenceDetail.md)
- [AdminConferenceList](docs/AdminConferenceList.md)
- [AdminConferenceSchoolDirectoryList](docs/AdminConferenceSchoolDirectoryList.md)
- [AdminConferenceSchoolDirectoryRow](docs/AdminConferenceSchoolDirectoryRow.md)
- [AdminConferenceship](docs/AdminConferenceship.md)
- [AdminConferenceshipsList](docs/AdminConferenceshipsList.md)
- [AdminContact](docs/AdminContact.md)
- [AdminContactLatestPositionsInner](docs/AdminContactLatestPositionsInner.md)
- [AdminContactList](docs/AdminContactList.md)
- [AdminContract](docs/AdminContract.md)
- [AdminContractCoach](docs/AdminContractCoach.md)
- [AdminContractList](docs/AdminContractList.md)
- [AdminContractRawContract](docs/AdminContractRawContract.md)
- [AdminContractRequestSearches](docs/AdminContractRequestSearches.md)
- [AdminContractRequestSearchesList](docs/AdminContractRequestSearchesList.md)
- [AdminContractRequestSearchesOptions](docs/AdminContractRequestSearchesOptions.md)
- [AdminDeal](docs/AdminDeal.md)
- [AdminDealDealDetail](docs/AdminDealDealDetail.md)
- [AdminDealRawContract](docs/AdminDealRawContract.md)
- [AdminDealStatuses](docs/AdminDealStatuses.md)
- [AdminDealStatusesLatestDeal](docs/AdminDealStatusesLatestDeal.md)
- [AdminDealStatusesList](docs/AdminDealStatusesList.md)
- [AdminDealStatusesOptions](docs/AdminDealStatusesOptions.md)
- [AdminDealsList](docs/AdminDealsList.md)
- [AdminDealsOptions](docs/AdminDealsOptions.md)
- [AdminDealsOptionsDealTypesInner](docs/AdminDealsOptionsDealTypesInner.md)
- [AdminDealsOptionsDealTypesInnerDealDetailFieldsInner](docs/AdminDealsOptionsDealTypesInnerDealDetailFieldsInner.md)
- [AdminDownload](docs/AdminDownload.md)
- [AdminEligibleCoachOption](docs/AdminEligibleCoachOption.md)
- [AdminFavorite](docs/AdminFavorite.md)
- [AdminFavoriteCategoryOption](docs/AdminFavoriteCategoryOption.md)
- [AdminFavoriteDetail](docs/AdminFavoriteDetail.md)
- [AdminFavoritesList](docs/AdminFavoritesList.md)
- [AdminFavoritesOptions](docs/AdminFavoritesOptions.md)
- [AdminFavoritesOptionsItemsInner](docs/AdminFavoritesOptionsItemsInner.md)
- [AdminFinancialStat](docs/AdminFinancialStat.md)
- [AdminFinancialStatsList](docs/AdminFinancialStatsList.md)
- [AdminFinancialsQcList](docs/AdminFinancialsQcList.md)
- [AdminFinancialsQcListMeta](docs/AdminFinancialsQcListMeta.md)
- [AdminFinancialsQcListMetaAllOfFilterOptions](docs/AdminFinancialsQcListMetaAllOfFilterOptions.md)
- [AdminFinancialsQcRow](docs/AdminFinancialsQcRow.md)
- [AdminFoiaContact](docs/AdminFoiaContact.md)
- [AdminFoiaContactsList](docs/AdminFoiaContactsList.md)
- [AdminFoiaFilterOption](docs/AdminFoiaFilterOption.md)
- [AdminFoiaFollowUpReport](docs/AdminFoiaFollowUpReport.md)
- [AdminFoiaFollowUpReportDataInner](docs/AdminFoiaFollowUpReportDataInner.md)
- [AdminFoiaFollowUpReportMeta](docs/AdminFoiaFollowUpReportMeta.md)
- [AdminFoiaLabel](docs/AdminFoiaLabel.md)
- [AdminFoiaLabelsList](docs/AdminFoiaLabelsList.md)
- [AdminFoiaRequest](docs/AdminFoiaRequest.md)
- [AdminFoiaRequestBuilderFormOptions](docs/AdminFoiaRequestBuilderFormOptions.md)
- [AdminFoiaRequestBuilderFormOptionsReportFilters](docs/AdminFoiaRequestBuilderFormOptionsReportFilters.md)
- [AdminFoiaRequestBuilderJob](docs/AdminFoiaRequestBuilderJob.md)
- [AdminFoiaRequestBuilderLog](docs/AdminFoiaRequestBuilderLog.md)
- [AdminFoiaRequestBuilderLogList](docs/AdminFoiaRequestBuilderLogList.md)
- [AdminFoiaRequestCoach](docs/AdminFoiaRequestCoach.md)
- [AdminFoiaRequestCoachContract](docs/AdminFoiaRequestCoachContract.md)
- [AdminFoiaRequestCoachesList](docs/AdminFoiaRequestCoachesList.md)
- [AdminFoiaRequestFinancialYear](docs/AdminFoiaRequestFinancialYear.md)
- [AdminFoiaRequestFinancialsList](docs/AdminFoiaRequestFinancialsList.md)
- [AdminFoiaRequestGame](docs/AdminFoiaRequestGame.md)
- [AdminFoiaRequestGamesList](docs/AdminFoiaRequestGamesList.md)
- [AdminFoiaRequestLetter](docs/AdminFoiaRequestLetter.md)
- [AdminFoiaRequestLetterSectionsInner](docs/AdminFoiaRequestLetterSectionsInner.md)
- [AdminFoiaRequestNote](docs/AdminFoiaRequestNote.md)
- [AdminFoiaRequestsList](docs/AdminFoiaRequestsList.md)
- [AdminFoiaVendorOption](docs/AdminFoiaVendorOption.md)
- [AdminFoiaVendorOptionDealsInner](docs/AdminFoiaVendorOptionDealsInner.md)
- [AdminGame](docs/AdminGame.md)
- [AdminGameContract](docs/AdminGameContract.md)
- [AdminGameContractUploaderJob](docs/AdminGameContractUploaderJob.md)
- [AdminGameContractsUploaderList](docs/AdminGameContractsUploaderList.md)
- [AdminGameContractsUploaderListMeta](docs/AdminGameContractsUploaderListMeta.md)
- [AdminGameContractsUploaderListMetaSeasonYearsInner](docs/AdminGameContractsUploaderListMetaSeasonYearsInner.md)
- [AdminGameContractsUploaderListMetaSeasonYearsInnerValue](docs/AdminGameContractsUploaderListMetaSeasonYearsInnerValue.md)
- [AdminGameSchoolRef](docs/AdminGameSchoolRef.md)
- [AdminGameSportRef](docs/AdminGameSportRef.md)
- [AdminGameStateRef](docs/AdminGameStateRef.md)
- [AdminGamesImportJob](docs/AdminGamesImportJob.md)
- [AdminGamesList](docs/AdminGamesList.md)
- [AdminGamesListMeta](docs/AdminGamesListMeta.md)
- [AdminGamesMassUpdateStatus](docs/AdminGamesMassUpdateStatus.md)
- [AdminGamesMassUpdateStatusMeta](docs/AdminGamesMassUpdateStatusMeta.md)
- [AdminGamesUploadStatus](docs/AdminGamesUploadStatus.md)
- [AdminGamesUploadStatusMeta](docs/AdminGamesUploadStatusMeta.md)
- [AdminImpersonation](docs/AdminImpersonation.md)
- [AdminImpersonationImpersonatedUser](docs/AdminImpersonationImpersonatedUser.md)
- [AdminIncomeReport](docs/AdminIncomeReport.md)
- [AdminIncomeReportCoachSummary](docs/AdminIncomeReportCoachSummary.md)
- [AdminIncomeReportContractStatusSummary](docs/AdminIncomeReportContractStatusSummary.md)
- [AdminIncomeReportList](docs/AdminIncomeReportList.md)
- [AdminIncomeReportListMeta](docs/AdminIncomeReportListMeta.md)
- [AdminIncomeReportRawContractSummary](docs/AdminIncomeReportRawContractSummary.md)
- [AdminInvoiceCreate](docs/AdminInvoiceCreate.md)
- [AdminInvoiceCreateInvoice](docs/AdminInvoiceCreateInvoice.md)
- [AdminInvoiceCreateInvoiceRecipientEdits](docs/AdminInvoiceCreateInvoiceRecipientEdits.md)
- [AdminInvoiceCreateInvoiceRecipientEditsAddedInner](docs/AdminInvoiceCreateInvoiceRecipientEditsAddedInner.md)
- [AdminInvoiceForm](docs/AdminInvoiceForm.md)
- [AdminInvoiceFormAccountContactsInner](docs/AdminInvoiceFormAccountContactsInner.md)
- [AdminInvoiceFormHints](docs/AdminInvoiceFormHints.md)
- [AdminInvoiceFormRecipientsInner](docs/AdminInvoiceFormRecipientsInner.md)
- [AdminInvoiceFormScheduleInner](docs/AdminInvoiceFormScheduleInner.md)
- [AdminInvoiceFormServicePeriodsInner](docs/AdminInvoiceFormServicePeriodsInner.md)
- [AdminInvoiceFormSettledInvoice](docs/AdminInvoiceFormSettledInvoice.md)
- [AdminInvoiceRow](docs/AdminInvoiceRow.md)
- [AdminInvoiceRowAction](docs/AdminInvoiceRowAction.md)
- [AdminInvoiceWrite](docs/AdminInvoiceWrite.md)
- [AdminInvoiceWriteInvoice](docs/AdminInvoiceWriteInvoice.md)
- [AdminInvoiceWriteInvoiceBillingAddressesAttributesInner](docs/AdminInvoiceWriteInvoiceBillingAddressesAttributesInner.md)
- [AdminInvoicesResponse](docs/AdminInvoicesResponse.md)
- [AdminInvoicesResponseMeta](docs/AdminInvoicesResponseMeta.md)
- [AdminInvoicesResponseMetaTotals](docs/AdminInvoicesResponseMetaTotals.md)
- [AdminNote](docs/AdminNote.md)
- [AdminNoteNotable](docs/AdminNoteNotable.md)
- [AdminNoteUser](docs/AdminNoteUser.md)
- [AdminNoteUserAccount](docs/AdminNoteUserAccount.md)
- [AdminNotesList](docs/AdminNotesList.md)
- [AdminNotesListMeta](docs/AdminNotesListMeta.md)
- [AdminNotesListMetaFilterOptions](docs/AdminNotesListMetaFilterOptions.md)
- [AdminNotesListMetaFilterOptionsNotableItemsInner](docs/AdminNotesListMetaFilterOptionsNotableItemsInner.md)
- [AdminNotesListMetaFilterOptionsNotableItemsInnerId](docs/AdminNotesListMetaFilterOptionsNotableItemsInnerId.md)
- [AdminPlayer](docs/AdminPlayer.md)
- [AdminPlayerDetail](docs/AdminPlayerDetail.md)
- [AdminPlayerFormOptions](docs/AdminPlayerFormOptions.md)
- [AdminPlayerImportJobs](docs/AdminPlayerImportJobs.md)
- [AdminPlayerImportJobsJobsInner](docs/AdminPlayerImportJobsJobsInner.md)
- [AdminPlayerList](docs/AdminPlayerList.md)
- [AdminPlayerStat](docs/AdminPlayerStat.md)
- [AdminPlayerStatFilterOptions](docs/AdminPlayerStatFilterOptions.md)
- [AdminPlayerStatFilterOptionsYearOptionsInner](docs/AdminPlayerStatFilterOptionsYearOptionsInner.md)
- [AdminPlayerStatPlayer](docs/AdminPlayerStatPlayer.md)
- [AdminPlayerStatSeason](docs/AdminPlayerStatSeason.md)
- [AdminPlayerStatSeasonSchool](docs/AdminPlayerStatSeasonSchool.md)
- [AdminPlayerStatSummary](docs/AdminPlayerStatSummary.md)
- [AdminPlayerStatsList](docs/AdminPlayerStatsList.md)
- [AdminPosition](docs/AdminPosition.md)
- [AdminPositionCoachSummary](docs/AdminPositionCoachSummary.md)
- [AdminPositionCompensationSummary](docs/AdminPositionCompensationSummary.md)
- [AdminPositionSchoolSummary](docs/AdminPositionSchoolSummary.md)
- [AdminPositionSeasonSummary](docs/AdminPositionSeasonSummary.md)
- [AdminPositionSportSummary](docs/AdminPositionSportSummary.md)
- [AdminPositionType](docs/AdminPositionType.md)
- [AdminPositionTypeGroupSummary](docs/AdminPositionTypeGroupSummary.md)
- [AdminPositionTypesList](docs/AdminPositionTypesList.md)
- [AdminPositionsList](docs/AdminPositionsList.md)
- [AdminRankingsEditor](docs/AdminRankingsEditor.md)
- [AdminRankingsEditorConference](docs/AdminRankingsEditorConference.md)
- [AdminRankingsEditorData](docs/AdminRankingsEditorData.md)
- [AdminRankingsEditorMeta](docs/AdminRankingsEditorMeta.md)
- [AdminRankingsEditorSchool](docs/AdminRankingsEditorSchool.md)
- [AdminRankingsUploadInfo](docs/AdminRankingsUploadInfo.md)
- [AdminRankingsUploadInfoMeta](docs/AdminRankingsUploadInfoMeta.md)
- [AdminRawContractGameMatch](docs/AdminRawContractGameMatch.md)
- [AdminRawContractText](docs/AdminRawContractText.md)
- [AdminRequestedItem](docs/AdminRequestedItem.md)
- [AdminRequestedItemFilterOption](docs/AdminRequestedItemFilterOption.md)
- [AdminRequestedItemList](docs/AdminRequestedItemList.md)
- [AdminRequestedItemListMeta](docs/AdminRequestedItemListMeta.md)
- [AdminRequestedItemListMetaAllOfFilterOptions](docs/AdminRequestedItemListMetaAllOfFilterOptions.md)
- [AdminRiNote](docs/AdminRiNote.md)
- [AdminRiNoteInput](docs/AdminRiNoteInput.md)
- [AdminRiNoteInputRiNote](docs/AdminRiNoteInputRiNote.md)
- [AdminRiNoteInputRiNoteQuickActions](docs/AdminRiNoteInputRiNoteQuickActions.md)
- [AdminSchool](docs/AdminSchool.md)
- [AdminSchoolDetail](docs/AdminSchoolDetail.md)
- [AdminSchoolDetailFinancialReportsInner](docs/AdminSchoolDetailFinancialReportsInner.md)
- [AdminSchoolDetailPrimaryConference](docs/AdminSchoolDetailPrimaryConference.md)
- [AdminSchoolDetailVendorStatusesInner](docs/AdminSchoolDetailVendorStatusesInner.md)
- [AdminSchoolGroup](docs/AdminSchoolGroup.md)
- [AdminSchoolGroupAccount](docs/AdminSchoolGroupAccount.md)
- [AdminSchoolGroupUser](docs/AdminSchoolGroupUser.md)
- [AdminSchoolGroupsList](docs/AdminSchoolGroupsList.md)
- [AdminSchoolGroupsListMeta](docs/AdminSchoolGroupsListMeta.md)
- [AdminSchoolGroupsListMetaFilterOptions](docs/AdminSchoolGroupsListMetaFilterOptions.md)
- [AdminSchoolList](docs/AdminSchoolList.md)
- [AdminSchoolName](docs/AdminSchoolName.md)
- [AdminSchoolNamesList](docs/AdminSchoolNamesList.md)
- [AdminSchoolRevenueList](docs/AdminSchoolRevenueList.md)
- [AdminSchoolRevenueListDataInner](docs/AdminSchoolRevenueListDataInner.md)
- [AdminSchoolRevenueListMeta](docs/AdminSchoolRevenueListMeta.md)
- [AdminSchoolRevenueListMetaImportFailuresInner](docs/AdminSchoolRevenueListMetaImportFailuresInner.md)
- [AdminSchoolRevenueListMetaJobs](docs/AdminSchoolRevenueListMetaJobs.md)
- [AdminSchoolRevenueListMetaYearOptionsInner](docs/AdminSchoolRevenueListMetaYearOptionsInner.md)
- [AdminSchoolSportRow](docs/AdminSchoolSportRow.md)
- [AdminSchoolSportRowSport](docs/AdminSchoolSportRowSport.md)
- [AdminSchoolUploadJob](docs/AdminSchoolUploadJob.md)
- [AdminSchoolUploadsIndex](docs/AdminSchoolUploadsIndex.md)
- [AdminSchoolUploadsIndexMeta](docs/AdminSchoolUploadsIndexMeta.md)
- [AdminScraper](docs/AdminScraper.md)
- [AdminScraperArgumentDef](docs/AdminScraperArgumentDef.md)
- [AdminScraperErrors](docs/AdminScraperErrors.md)
- [AdminScraperJobsList](docs/AdminScraperJobsList.md)
- [AdminScraperRunningJob](docs/AdminScraperRunningJob.md)
- [AdminScrapersList](docs/AdminScrapersList.md)
- [AdminSeasonStatsEditorField](docs/AdminSeasonStatsEditorField.md)
- [AdminSeasonStatsEditorList](docs/AdminSeasonStatsEditorList.md)
- [AdminSeasonStatsEditorListMeta](docs/AdminSeasonStatsEditorListMeta.md)
- [AdminSeasonStatsEditorSeason](docs/AdminSeasonStatsEditorSeason.md)
- [AdminSeasonStatsImportJob](docs/AdminSeasonStatsImportJob.md)
- [AdminSeasonStatsImportsList](docs/AdminSeasonStatsImportsList.md)
- [AdminSeasonStatsImportsListMeta](docs/AdminSeasonStatsImportsListMeta.md)
- [AdminSport](docs/AdminSport.md)
- [AdminSportCashflow](docs/AdminSportCashflow.md)
- [AdminSportCashflowsList](docs/AdminSportCashflowsList.md)
- [AdminSportPosition](docs/AdminSportPosition.md)
- [AdminSportPositionsList](docs/AdminSportPositionsList.md)
- [AdminSportReportSummary](docs/AdminSportReportSummary.md)
- [AdminSportTimeOfYear](docs/AdminSportTimeOfYear.md)
- [AdminSportsList](docs/AdminSportsList.md)
- [AdminSubdivisionMembership](docs/AdminSubdivisionMembership.md)
- [AdminSubdivisionMembershipsList](docs/AdminSubdivisionMembershipsList.md)
- [AdminSystemSetting](docs/AdminSystemSetting.md)
- [AdminSystemSettingErrors](docs/AdminSystemSettingErrors.md)
- [AdminSystemSettingFieldErrors](docs/AdminSystemSettingFieldErrors.md)
- [AdminSystemSettingLicenseAgreement](docs/AdminSystemSettingLicenseAgreement.md)
- [AdminSystemSettingMessage](docs/AdminSystemSettingMessage.md)
- [AdminTerminationAgreement](docs/AdminTerminationAgreement.md)
- [AdminTerminationAgreementCoach](docs/AdminTerminationAgreementCoach.md)
- [AdminTerminationAgreementList](docs/AdminTerminationAgreementList.md)
- [AdminTerminationAgreementRawContract](docs/AdminTerminationAgreementRawContract.md)
- [AdminUpload](docs/AdminUpload.md)
- [AdminUploadAccountOption](docs/AdminUploadAccountOption.md)
- [AdminUploadsList](docs/AdminUploadsList.md)
- [AdminUser](docs/AdminUser.md)
- [AdminUserActivityInner](docs/AdminUserActivityInner.md)
- [AdminUserActivityInnerRequestsInner](docs/AdminUserActivityInnerRequestsInner.md)
- [AdminUserCoach](docs/AdminUserCoach.md)
- [AdminUserSubscription](docs/AdminUserSubscription.md)
- [AdminUsersList](docs/AdminUsersList.md)
- [AdminUsersListMeta](docs/AdminUsersListMeta.md)
- [AdminUsersListMetaFilterOptions](docs/AdminUsersListMetaFilterOptions.md)
- [AdminVendor](docs/AdminVendor.md)
- [AdminVendorContract](docs/AdminVendorContract.md)
- [AdminVendorContractsList](docs/AdminVendorContractsList.md)
- [AdminVendorDetail](docs/AdminVendorDetail.md)
- [AdminVendorValidationError](docs/AdminVendorValidationError.md)
- [AdminVendorValidationErrorConflictingVendor](docs/AdminVendorValidationErrorConflictingVendor.md)
- [AdminVendorsList](docs/AdminVendorsList.md)
- [AdminVendorsOptions](docs/AdminVendorsOptions.md)
- [AdminYoutubeVideo](docs/AdminYoutubeVideo.md)
- [AdminYoutubeVideoCoach](docs/AdminYoutubeVideoCoach.md)
- [AdminYoutubeVideoList](docs/AdminYoutubeVideoList.md)
- [AdminYoutubeVideoListMeta](docs/AdminYoutubeVideoListMeta.md)
- [AdminYoutubeVideoListMetaAllOfFilterOptions](docs/AdminYoutubeVideoListMetaAllOfFilterOptions.md)
- [AdminYoutubeVideoListMetaAllOfFilterOptionsStatesInner](docs/AdminYoutubeVideoListMetaAllOfFilterOptionsStatesInner.md)
- [Administrator](docs/Administrator.md)
- [AdministratorCollection](docs/AdministratorCollection.md)
- [AdministratorSearchResultCollection](docs/AdministratorSearchResultCollection.md)
- [ApparelDealUpdate](docs/ApparelDealUpdate.md)
- [ApparelDealUpdateSportsInner](docs/ApparelDealUpdateSportsInner.md)
- [AsstCoachEntry](docs/AsstCoachEntry.md)
- [AsstCoachSchool](docs/AsstCoachSchool.md)
- [AthleticProfileShow](docs/AthleticProfileShow.md)
- [AthleticProfileShowContactsInner](docs/AthleticProfileShowContactsInner.md)
- [AthleticProfileShowDealsInner](docs/AthleticProfileShowDealsInner.md)
- [AthleticProfileShowFinancialInfo](docs/AthleticProfileShowFinancialInfo.md)
- [AthleticProfileShowFinancials](docs/AthleticProfileShowFinancials.md)
- [AthleticProfileShowFinancialsRevenuesInner](docs/AthleticProfileShowFinancialsRevenuesInner.md)
- [AthleticProfileShowGamesInner](docs/AthleticProfileShowGamesInner.md)
- [AthleticProfileShowGuaranteesInner](docs/AthleticProfileShowGuaranteesInner.md)
- [AthleticProfileShowPermissions](docs/AthleticProfileShowPermissions.md)
- [AthleticProfileShowPersonnelInner](docs/AthleticProfileShowPersonnelInner.md)
- [AthleticProfileShowSchool](docs/AthleticProfileShowSchool.md)
- [AthleticProfileShowSportCoachStaff](docs/AthleticProfileShowSportCoachStaff.md)
- [AthleticProfileShowSportCoachStaffAssistantsInner](docs/AthleticProfileShowSportCoachStaffAssistantsInner.md)
- [AthleticProfileShowSportCoachStaffHeadCoach](docs/AthleticProfileShowSportCoachStaffHeadCoach.md)
- [AthleticProfileShowSportCoachStaffHeadCoachCareerInner](docs/AthleticProfileShowSportCoachStaffHeadCoachCareerInner.md)
- [AthleticProfileShowSportCoachStaffHeadCoachYearOne](docs/AthleticProfileShowSportCoachStaffHeadCoachYearOne.md)
- [AthleticProfileShowSportCoachStaffQuadrantPointsInner](docs/AthleticProfileShowSportCoachStaffQuadrantPointsInner.md)
- [AthleticProfileShowSportCoachStaffStaffPool](docs/AthleticProfileShowSportCoachStaffStaffPool.md)
- [AthleticProfileShowSportCoachStaffSupportStaffInner](docs/AthleticProfileShowSportCoachStaffSupportStaffInner.md)
- [AthleticProfileShowSportFinancials](docs/AthleticProfileShowSportFinancials.md)
- [AthleticProfileShowSportFinancialsCostBuild](docs/AthleticProfileShowSportFinancialsCostBuild.md)
- [AthleticProfileShowSportFinancialsCostBuildAssistantPool](docs/AthleticProfileShowSportFinancialsCostBuildAssistantPool.md)
- [AthleticProfileShowSportFinancialsCostBuildGuaranteesNet](docs/AthleticProfileShowSportFinancialsCostBuildGuaranteesNet.md)
- [AthleticProfileShowSportFinancialsCostBuildHeadCoach](docs/AthleticProfileShowSportFinancialsCostBuildHeadCoach.md)
- [AthleticProfileShowSportFinancialsCostBuildSupportStaffInner](docs/AthleticProfileShowSportFinancialsCostBuildSupportStaffInner.md)
- [AthleticProfileShowSportFinancialsCostPerWin](docs/AthleticProfileShowSportFinancialsCostPerWin.md)
- [AthleticProfileShowSportFinancialsCostPerWinCheapest](docs/AthleticProfileShowSportFinancialsCostPerWinCheapest.md)
- [AthleticProfileShowSportFinancialsDeptLine](docs/AthleticProfileShowSportFinancialsDeptLine.md)
- [AthleticProfileShowSportFinancialsFrsSplit](docs/AthleticProfileShowSportFinancialsFrsSplit.md)
- [AthleticProfileShowSportFinancialsQuadrant](docs/AthleticProfileShowSportFinancialsQuadrant.md)
- [AthleticProfileShowSportFinancialsQuadrantPointsInner](docs/AthleticProfileShowSportFinancialsQuadrantPointsInner.md)
- [AthleticProfileShowSportGuarantees](docs/AthleticProfileShowSportGuarantees.md)
- [AthleticProfileShowSportGuaranteesAgreementWindow](docs/AthleticProfileShowSportGuaranteesAgreementWindow.md)
- [AthleticProfileShowSportGuaranteesAgreementsInner](docs/AthleticProfileShowSportGuaranteesAgreementsInner.md)
- [AthleticProfileShowSportGuaranteesQuadrant](docs/AthleticProfileShowSportGuaranteesQuadrant.md)
- [AthleticProfileShowSportGuaranteesQuadrantPointsInner](docs/AthleticProfileShowSportGuaranteesQuadrantPointsInner.md)
- [AthleticProfileShowSportGuaranteesSummary](docs/AthleticProfileShowSportGuaranteesSummary.md)
- [AthleticProfileShowSportHistory](docs/AthleticProfileShowSportHistory.md)
- [AthleticProfileShowSportHistoryChurn](docs/AthleticProfileShowSportHistoryChurn.md)
- [AthleticProfileShowSportHistoryChurnTransitionsInner](docs/AthleticProfileShowSportHistoryChurnTransitionsInner.md)
- [AthleticProfileShowSportHistorySeasonsInner](docs/AthleticProfileShowSportHistorySeasonsInner.md)
- [AthleticProfileShowSportOverview](docs/AthleticProfileShowSportOverview.md)
- [AthleticProfileShowSportOverviewGuarantees](docs/AthleticProfileShowSportOverviewGuarantees.md)
- [AthleticProfileShowSportOverviewGuaranteesUpcomingInner](docs/AthleticProfileShowSportOverviewGuaranteesUpcomingInner.md)
- [AthleticProfileShowSportOverviewHeadCoach](docs/AthleticProfileShowSportOverviewHeadCoach.md)
- [AthleticProfileShowSportOverviewPayLadderInner](docs/AthleticProfileShowSportOverviewPayLadderInner.md)
- [AthleticProfileShowSportOverviewQuadrantPointsInner](docs/AthleticProfileShowSportOverviewQuadrantPointsInner.md)
- [AthleticProfileShowSportOverviewSeasonsInner](docs/AthleticProfileShowSportOverviewSeasonsInner.md)
- [AthleticProfileShowSportsOverviewInner](docs/AthleticProfileShowSportsOverviewInner.md)
- [AthleticProfileShowTabSportsInner](docs/AthleticProfileShowTabSportsInner.md)
- [AthleticsSoftwareDealUpdate](docs/AthleticsSoftwareDealUpdate.md)
- [AuditedFinancialReportStatus](docs/AuditedFinancialReportStatus.md)
- [AuditedFinancialReportStatusCollection](docs/AuditedFinancialReportStatusCollection.md)
- [AvailableGameContract](docs/AvailableGameContract.md)
- [Avatar](docs/Avatar.md)
- [AverageCompensation](docs/AverageCompensation.md)
- [BatchGuaranteeEconomicsRequest](docs/BatchGuaranteeEconomicsRequest.md)
- [BookstoreDealUpdate](docs/BookstoreDealUpdate.md)
- [BulkCreateGamePostSearchesRequest](docs/BulkCreateGamePostSearchesRequest.md)
- [BulkCreateGamePostSearchesRequestIntentsInner](docs/BulkCreateGamePostSearchesRequestIntentsInner.md)
- [BulkCreateGamePostSearchesRequestPostsInner](docs/BulkCreateGamePostSearchesRequestPostsInner.md)
- [BulkCreateGames201Response](docs/BulkCreateGames201Response.md)
- [BulkCreateGames422Response](docs/BulkCreateGames422Response.md)
- [BulkCreateGames422ResponseErrorsValue](docs/BulkCreateGames422ResponseErrorsValue.md)
- [BulkCreateGamesRequest](docs/BulkCreateGamesRequest.md)
- [BulkCreateGamesRequestGamesInner](docs/BulkCreateGamesRequestGamesInner.md)
- [BulkGamePostSearchResult](docs/BulkGamePostSearchResult.md)
- [BulkUpdateAdminContractRequestSearchesRequest](docs/BulkUpdateAdminContractRequestSearchesRequest.md)
- [BulkUpdateAdminSeasonStatsEditor200Response](docs/BulkUpdateAdminSeasonStatsEditor200Response.md)
- [BulkUpdateAdminSeasonStatsEditorRequest](docs/BulkUpdateAdminSeasonStatsEditorRequest.md)
- [BulkUpdateGamePostSearchesRequest](docs/BulkUpdateGamePostSearchesRequest.md)
- [BulkUpdateGamePostSearchesRequestPostsInner](docs/BulkUpdateGamePostSearchesRequestPostsInner.md)
- [BuyoutInputs](docs/BuyoutInputs.md)
- [COLIAdjusted](docs/COLIAdjusted.md)
- [Cashflow](docs/Cashflow.md)
- [CashflowCollection](docs/CashflowCollection.md)
- [CashflowEntry](docs/CashflowEntry.md)
- [CashflowGroupItem](docs/CashflowGroupItem.md)
- [CashflowGroupStats](docs/CashflowGroupStats.md)
- [CashflowGroupsResponse](docs/CashflowGroupsResponse.md)
- [CashflowSportStat](docs/CashflowSportStat.md)
- [Category](docs/Category.md)
- [CategoryCollection](docs/CategoryCollection.md)
- [Coach](docs/Coach.md)
- [CoachCollection](docs/CoachCollection.md)
- [CoachCompensation](docs/CoachCompensation.md)
- [CoachCompensationEntry](docs/CoachCompensationEntry.md)
- [CoachCompensationTab](docs/CoachCompensationTab.md)
- [CoachCompensationTabChartData](docs/CoachCompensationTabChartData.md)
- [CoachCompensationTabChartDataConferenceAvgOverTimeInner](docs/CoachCompensationTabChartDataConferenceAvgOverTimeInner.md)
- [CoachCompensationTabChartDataCurrentBreakdown](docs/CoachCompensationTabChartDataCurrentBreakdown.md)
- [CoachCompensationTabChartDataTotalCompOverTimeInner](docs/CoachCompensationTabChartDataTotalCompOverTimeInner.md)
- [CoachCompensationTabComparisons](docs/CoachCompensationTabComparisons.md)
- [CoachCompensationTabQuartiles](docs/CoachCompensationTabQuartiles.md)
- [CoachCompensationTabQuartilesRowsInner](docs/CoachCompensationTabQuartilesRowsInner.md)
- [CoachCompensationTabSidebar](docs/CoachCompensationTabSidebar.md)
- [CoachCompensationTabSidebarCoachingStaffInner](docs/CoachCompensationTabSidebarCoachingStaffInner.md)
- [CoachCompensationTabSidebarCoachingStaffInnerSalarySource](docs/CoachCompensationTabSidebarCoachingStaffInnerSalarySource.md)
- [CoachCompensationTabSidebarContractsInner](docs/CoachCompensationTabSidebarContractsInner.md)
- [CoachCompensationTabSidebarIncomeReportsInner](docs/CoachCompensationTabSidebarIncomeReportsInner.md)
- [CoachCoworkerHistoryTab](docs/CoachCoworkerHistoryTab.md)
- [CoachPositionEntry](docs/CoachPositionEntry.md)
- [CoachProfile](docs/CoachProfile.md)
- [CoachProfileOverview](docs/CoachProfileOverview.md)
- [CoachRecordTab](docs/CoachRecordTab.md)
- [CoachRecruitingTab](docs/CoachRecruitingTab.md)
- [CoachRecruitingTabConferenceComparison](docs/CoachRecruitingTabConferenceComparison.md)
- [CoachRecruitingTabMetadata](docs/CoachRecruitingTabMetadata.md)
- [CoachRecruitingTabRecruitingBudgets](docs/CoachRecruitingTabRecruitingBudgets.md)
- [CoachSearchResult](docs/CoachSearchResult.md)
- [CoachSearchResultCollection](docs/CoachSearchResultCollection.md)
- [CoachSnapshot](docs/CoachSnapshot.md)
- [CoachVideoEntry](docs/CoachVideoEntry.md)
- [CoachVideosTab](docs/CoachVideosTab.md)
- [ColiData](docs/ColiData.md)
- [CompStats](docs/CompStats.md)
- [CompareColi404Response](docs/CompareColi404Response.md)
- [CompareColi422Response](docs/CompareColi422Response.md)
- [ComparisonSection](docs/ComparisonSection.md)
- [ComparisonSectionCoachesInner](docs/ComparisonSectionCoachesInner.md)
- [Compensation](docs/Compensation.md)
- [CompensationClosureInput](docs/CompensationClosureInput.md)
- [CompensationClosureRequest](docs/CompensationClosureRequest.md)
- [CompensationClosureResponse](docs/CompensationClosureResponse.md)
- [CompensationClosureResponseCompensation](docs/CompensationClosureResponseCompensation.md)
- [CompensationClosureResponseCompensationPositionsInner](docs/CompensationClosureResponseCompensationPositionsInner.md)
- [CompensationClosureResponseRequestedItem](docs/CompensationClosureResponseRequestedItem.md)
- [CompensationCollection](docs/CompensationCollection.md)
- [CompensationComparisonCohortStats](docs/CompensationComparisonCohortStats.md)
- [CompensationComparisonCompVisibility](docs/CompensationComparisonCompVisibility.md)
- [CompensationComparisonResolvedScope](docs/CompensationComparisonResolvedScope.md)
- [CompensationComparisonResolvedScopeConference](docs/CompensationComparisonResolvedScopeConference.md)
- [CompensationComparisonResolvedScopeSchoolsInner](docs/CompensationComparisonResolvedScopeSchoolsInner.md)
- [CompensationComparisonResult](docs/CompensationComparisonResult.md)
- [CompensationComparisonRow](docs/CompensationComparisonRow.md)
- [CompensationCreateRequest](docs/CompensationCreateRequest.md)
- [CompensationCreated](docs/CompensationCreated.md)
- [CompensationRow](docs/CompensationRow.md)
- [CompensationVerificationChange](docs/CompensationVerificationChange.md)
- [CompensationVerificationChangeUser](docs/CompensationVerificationChangeUser.md)
- [CompensationVerificationStatusMeta](docs/CompensationVerificationStatusMeta.md)
- [CompensationVerificationStatusMetaCountsByStatus](docs/CompensationVerificationStatusMetaCountsByStatus.md)
- [CompensationVerificationStatusRow](docs/CompensationVerificationStatusRow.md)
- [CompensationVerificationStatusValue](docs/CompensationVerificationStatusValue.md)
- [ConcessionDealUpdate](docs/ConcessionDealUpdate.md)
- [Conference](docs/Conference.md)
- [ConferenceAdminCompensationResponse](docs/ConferenceAdminCompensationResponse.md)
- [ConferenceCashflowStatsResponse](docs/ConferenceCashflowStatsResponse.md)
- [ConferenceCollection](docs/ConferenceCollection.md)
- [ConferenceDepartmentStaffResponse](docs/ConferenceDepartmentStaffResponse.md)
- [ConferenceDirectorsCupResponse](docs/ConferenceDirectorsCupResponse.md)
- [ConferencePositionEntry](docs/ConferencePositionEntry.md)
- [ConferencePositionStatsResponse](docs/ConferencePositionStatsResponse.md)
- [Conferenceship](docs/Conferenceship.md)
- [ConferenceshipCollection](docs/ConferenceshipCollection.md)
- [Contact](docs/Contact.md)
- [ContactCollection](docs/ContactCollection.md)
- [ContactSearchCoachOptions](docs/ContactSearchCoachOptions.md)
- [ContactSearchCoachOptionsCoachesInner](docs/ContactSearchCoachOptionsCoachesInner.md)
- [ContactSearchCoachOptionsSportsInner](docs/ContactSearchCoachOptionsSportsInner.md)
- [ContactSearchCollection](docs/ContactSearchCollection.md)
- [ContactSearchEntry](docs/ContactSearchEntry.md)
- [Contract](docs/Contract.md)
- [ContractCollection](docs/ContractCollection.md)
- [ContractCreateOnRawContract](docs/ContractCreateOnRawContract.md)
- [ContractErrorsResponse](docs/ContractErrorsResponse.md)
- [ContractFileReplaced](docs/ContractFileReplaced.md)
- [ContractHistoryCollection](docs/ContractHistoryCollection.md)
- [ContractHistoryEntry](docs/ContractHistoryEntry.md)
- [ContractHistoryEntryChangesValue](docs/ContractHistoryEntryChangesValue.md)
- [ContractHistoryEntryOauthApplication](docs/ContractHistoryEntryOauthApplication.md)
- [ContractHistoryEntryUser](docs/ContractHistoryEntryUser.md)
- [ContractTermOption](docs/ContractTermOption.md)
- [ContractTerms](docs/ContractTerms.md)
- [ContractTermsSource](docs/ContractTermsSource.md)
- [ContractVerification](docs/ContractVerification.md)
- [ContractVerificationInput](docs/ContractVerificationInput.md)
- [ContractVerificationRevocationInput](docs/ContractVerificationRevocationInput.md)
- [CopyPositionsForYearRequest](docs/CopyPositionsForYearRequest.md)
- [CopyPositionsForYearResponse](docs/CopyPositionsForYearResponse.md)
- [CopyToNextYearResponse](docs/CopyToNextYearResponse.md)
- [CoworkerEntry](docs/CoworkerEntry.md)
- [CoworkerTenure](docs/CoworkerTenure.md)
- [CreateAccountUser422Response](docs/CreateAccountUser422Response.md)
- [CreateAccountUserRequest](docs/CreateAccountUserRequest.md)
- [CreateAccountUserRequestUser](docs/CreateAccountUserRequestUser.md)
- [CreateAdminArchiveTransferRequest](docs/CreateAdminArchiveTransferRequest.md)
- [CreateAdminArchiveTransferRequestArchiveTransferRequest](docs/CreateAdminArchiveTransferRequestArchiveTransferRequest.md)
- [CreateAdminCoachContractRequestImport](docs/CreateAdminCoachContractRequestImport.md)
- [CreateAdminCoachMergeLogRequest](docs/CreateAdminCoachMergeLogRequest.md)
- [CreateAdminCoachProfileMatch200Response](docs/CreateAdminCoachProfileMatch200Response.md)
- [CreateAdminCoachRequest](docs/CreateAdminCoachRequest.md)
- [CreateAdminCoachRequestCoach](docs/CreateAdminCoachRequestCoach.md)
- [CreateAdminCoachRequestCoachAvatarAttributes](docs/CreateAdminCoachRequestCoachAvatarAttributes.md)
- [CreateAdminConferencesRequest](docs/CreateAdminConferencesRequest.md)
- [CreateAdminConferencesRequestConference](docs/CreateAdminConferencesRequestConference.md)
- [CreateAdminConferenceshipsRequest](docs/CreateAdminConferenceshipsRequest.md)
- [CreateAdminConferenceshipsRequestConferenceship](docs/CreateAdminConferenceshipsRequestConferenceship.md)
- [CreateAdminContractRequestContract](docs/CreateAdminContractRequestContract.md)
- [CreateAdminContractRequestRawContract](docs/CreateAdminContractRequestRawContract.md)
- [CreateAdminDealRequest](docs/CreateAdminDealRequest.md)
- [CreateAdminDealRequestDeal](docs/CreateAdminDealRequestDeal.md)
- [CreateAdminDealRequestDealRawContractAttributes](docs/CreateAdminDealRequestDealRawContractAttributes.md)
- [CreateAdminDealStatusesRequest](docs/CreateAdminDealStatusesRequest.md)
- [CreateAdminDealStatusesRequestDealStatus](docs/CreateAdminDealStatusesRequestDealStatus.md)
- [CreateAdminDeskReport503Response](docs/CreateAdminDeskReport503Response.md)
- [CreateAdminDeskReportArtifact201Response](docs/CreateAdminDeskReportArtifact201Response.md)
- [CreateAdminFoiaContactRequest](docs/CreateAdminFoiaContactRequest.md)
- [CreateAdminFoiaContactRequestFoiaContact](docs/CreateAdminFoiaContactRequestFoiaContact.md)
- [CreateAdminFoiaLabelRequest](docs/CreateAdminFoiaLabelRequest.md)
- [CreateAdminFoiaLabelRequestFoiaLabel](docs/CreateAdminFoiaLabelRequestFoiaLabel.md)
- [CreateAdminFoiaRequestBulkQuickActionsRequest](docs/CreateAdminFoiaRequestBulkQuickActionsRequest.md)
- [CreateAdminFoiaRequestBulkQuickActionsRequestBulkQuickActions](docs/CreateAdminFoiaRequestBulkQuickActionsRequestBulkQuickActions.md)
- [CreateAdminImpersonationsRequest](docs/CreateAdminImpersonationsRequest.md)
- [CreateAdminIncomeReportRequestIncomeReport](docs/CreateAdminIncomeReportRequestIncomeReport.md)
- [CreateAdminPositionRequest](docs/CreateAdminPositionRequest.md)
- [CreateAdminPositionRequestPosition](docs/CreateAdminPositionRequestPosition.md)
- [CreateAdminPositionRequestPositionDeparture](docs/CreateAdminPositionRequestPositionDeparture.md)
- [CreateAdminSchoolDealRequest](docs/CreateAdminSchoolDealRequest.md)
- [CreateAdminSchoolGameRequest](docs/CreateAdminSchoolGameRequest.md)
- [CreateAdminSchoolNamesRequest](docs/CreateAdminSchoolNamesRequest.md)
- [CreateAdminSchoolNamesRequestSchoolName](docs/CreateAdminSchoolNamesRequestSchoolName.md)
- [CreateAdminSchoolRequestSchool](docs/CreateAdminSchoolRequestSchool.md)
- [CreateAdminSchoolRequestSchoolSchoolAlternateNamesAttributesInner](docs/CreateAdminSchoolRequestSchoolSchoolAlternateNamesAttributesInner.md)
- [CreateAdminSchoolRevenue201Response](docs/CreateAdminSchoolRevenue201Response.md)
- [CreateAdminSchoolUploadRequestSchoolUpload](docs/CreateAdminSchoolUploadRequestSchoolUpload.md)
- [CreateAdminSubdivisionMembershipRequest](docs/CreateAdminSubdivisionMembershipRequest.md)
- [CreateAdminSubdivisionMembershipRequestSubdivisionMembership](docs/CreateAdminSubdivisionMembershipRequestSubdivisionMembership.md)
- [CreateAdminUserRequest](docs/CreateAdminUserRequest.md)
- [CreateAdminUserRequestUser](docs/CreateAdminUserRequestUser.md)
- [CreateAdminVendorsRequest](docs/CreateAdminVendorsRequest.md)
- [CreateAdminVendorsRequestVendor](docs/CreateAdminVendorsRequestVendor.md)
- [CreateCompensationRequest](docs/CreateCompensationRequest.md)
- [CreateContactRequest](docs/CreateContactRequest.md)
- [CreateContactRequestContact](docs/CreateContactRequestContact.md)
- [CreateContactSearchRequest](docs/CreateContactSearchRequest.md)
- [CreateContactSearchRequestContact](docs/CreateContactSearchRequestContact.md)
- [CreateContractDirectUpload200Response](docs/CreateContractDirectUpload200Response.md)
- [CreateContractDirectUpload200ResponseDirectUpload](docs/CreateContractDirectUpload200ResponseDirectUpload.md)
- [CreateContractDirectUploadRequest](docs/CreateContractDirectUploadRequest.md)
- [CreateContractDirectUploadRequestBlob](docs/CreateContractDirectUploadRequestBlob.md)
- [CreateContractVerificationRequest](docs/CreateContractVerificationRequest.md)
- [CreateDealVerificationRequest](docs/CreateDealVerificationRequest.md)
- [CreateDeskRequest201Response](docs/CreateDeskRequest201Response.md)
- [CreateDeskRequestRequest](docs/CreateDeskRequestRequest.md)
- [CreateFavorite201Response](docs/CreateFavorite201Response.md)
- [CreateFavoriteRequest](docs/CreateFavoriteRequest.md)
- [CreateFavoritesCategoryRequest](docs/CreateFavoritesCategoryRequest.md)
- [CreateFirstRequestedItemNoteRequest](docs/CreateFirstRequestedItemNoteRequest.md)
- [CreateFirstRequestedItemNoteRequestRiNote](docs/CreateFirstRequestedItemNoteRequestRiNote.md)
- [CreateFoiaRequestBuilderRequest](docs/CreateFoiaRequestBuilderRequest.md)
- [CreateFoiaRequestBuilderRequestFoiaRequestBuilder](docs/CreateFoiaRequestBuilderRequestFoiaRequestBuilder.md)
- [CreateFoiaRequestRequest](docs/CreateFoiaRequestRequest.md)
- [CreateFoiaRequestRequestFoiaRequest](docs/CreateFoiaRequestRequestFoiaRequest.md)
- [CreateFrsExport422Response](docs/CreateFrsExport422Response.md)
- [CreateFrsExportRequest](docs/CreateFrsExportRequest.md)
- [CreateGamePostSearchRequest](docs/CreateGamePostSearchRequest.md)
- [CreateGamePostSearchRequestGamePost](docs/CreateGamePostSearchRequestGamePost.md)
- [CreateGameRequest](docs/CreateGameRequest.md)
- [CreateGameRequestGame](docs/CreateGameRequestGame.md)
- [CreateMcpEventRequest](docs/CreateMcpEventRequest.md)
- [CreateMcpEventRequestMcpEvent](docs/CreateMcpEventRequestMcpEvent.md)
- [CreateNoteRequest](docs/CreateNoteRequest.md)
- [CreatePageViewRequest](docs/CreatePageViewRequest.md)
- [CreatePasswordReset200Response](docs/CreatePasswordReset200Response.md)
- [CreatePasswordResetRequest](docs/CreatePasswordResetRequest.md)
- [CreatePasswordResetRequestUser](docs/CreatePasswordResetRequestUser.md)
- [CreatePendingContract201Response](docs/CreatePendingContract201Response.md)
- [CreatePlayerRequest](docs/CreatePlayerRequest.md)
- [CreatePlayerRequestPlayer](docs/CreatePlayerRequestPlayer.md)
- [CreatePlayerRequestPlayerPlayerStatsAttributesInner](docs/CreatePlayerRequestPlayerPlayerStatsAttributesInner.md)
- [CreatePlayerStatRequest](docs/CreatePlayerStatRequest.md)
- [CreatePlayerStatRequestPlayerStat](docs/CreatePlayerStatRequestPlayerStat.md)
- [CreatePositionTypeRequest](docs/CreatePositionTypeRequest.md)
- [CreatePositionTypeRequestPositionType](docs/CreatePositionTypeRequestPositionType.md)
- [CreateScheduleIntentRequest](docs/CreateScheduleIntentRequest.md)
- [CreateScheduleIntentRequestScheduleIntent](docs/CreateScheduleIntentRequestScheduleIntent.md)
- [CreateScheduleTournamentRequest](docs/CreateScheduleTournamentRequest.md)
- [CreateScheduleTournamentRequestScheduleTournament](docs/CreateScheduleTournamentRequestScheduleTournament.md)
- [CreateSchedulingMessage422Response](docs/CreateSchedulingMessage422Response.md)
- [CreateSchoolGroupRequest](docs/CreateSchoolGroupRequest.md)
- [CreateSchoolGroupRequestSchoolGroup](docs/CreateSchoolGroupRequestSchoolGroup.md)
- [CreateSeasonRequest](docs/CreateSeasonRequest.md)
- [CreateSportRequest](docs/CreateSportRequest.md)
- [CreateSportRequestSport](docs/CreateSportRequestSport.md)
- [CreateSubscriptionRequestSubscription](docs/CreateSubscriptionRequestSubscription.md)
- [CreateSubscriptionRequestSubscriptionSubscriptionYearsAttributesInner](docs/CreateSubscriptionRequestSubscriptionSubscriptionYearsAttributesInner.md)
- [CreateTeamScheduleFavorite201Response](docs/CreateTeamScheduleFavorite201Response.md)
- [CreateTeamScheduleFavoriteRequest](docs/CreateTeamScheduleFavoriteRequest.md)
- [CreateTerminationAgreementRequestTerminationAgreement](docs/CreateTerminationAgreementRequestTerminationAgreement.md)
- [CreateUpload201Response](docs/CreateUpload201Response.md)
- [CreateYoutubeVideoRequest](docs/CreateYoutubeVideoRequest.md)
- [CreateYoutubeVideoRequestYoutubeVideo](docs/CreateYoutubeVideoRequestYoutubeVideo.md)
- [CtbCompensationAppliedException](docs/CtbCompensationAppliedException.md)
- [CtbCompensationApplyInput](docs/CtbCompensationApplyInput.md)
- [CtbCompensationApplyRequest](docs/CtbCompensationApplyRequest.md)
- [CtbCompensationApplyResponse](docs/CtbCompensationApplyResponse.md)
- [CtbCompensationExpectedRequest](docs/CtbCompensationExpectedRequest.md)
- [CtbFoundationEmployeeCompensationApplyInput](docs/CtbFoundationEmployeeCompensationApplyInput.md)
- [CtbGraduateAssistantCompensationApplyInput](docs/CtbGraduateAssistantCompensationApplyInput.md)
- [CtbNotEmployedCompensationApplyInput](docs/CtbNotEmployedCompensationApplyInput.md)
- [CtbThirdPartyContractorCompensationApplyInput](docs/CtbThirdPartyContractorCompensationApplyInput.md)
- [CtbVolunteerCompensationApplyInput](docs/CtbVolunteerCompensationApplyInput.md)
- [Deal](docs/Deal.md)
- [DealCollection](docs/DealCollection.md)
- [DealDetail](docs/DealDetail.md)
- [DealDetailPosition](docs/DealDetailPosition.md)
- [DealDetailVendor](docs/DealDetailVendor.md)
- [DealErrorsResponse](docs/DealErrorsResponse.md)
- [DealSearchResult](docs/DealSearchResult.md)
- [DealSearchResultCollection](docs/DealSearchResultCollection.md)
- [DealStatus](docs/DealStatus.md)
- [DealStatusCollection](docs/DealStatusCollection.md)
- [DealUpdateAmount](docs/DealUpdateAmount.md)
- [DealUpdateCount](docs/DealUpdateCount.md)
- [DealUpdateDetail](docs/DealUpdateDetail.md)
- [DealUpdateMonths](docs/DealUpdateMonths.md)
- [DealUpdateOnsiteAgents](docs/DealUpdateOnsiteAgents.md)
- [DealUpdatePartner](docs/DealUpdatePartner.md)
- [DealUpdatePercent](docs/DealUpdatePercent.md)
- [DealUpdateResult](docs/DealUpdateResult.md)
- [DealVerification](docs/DealVerification.md)
- [DealVerificationInput](docs/DealVerificationInput.md)
- [DealVerificationRevocationInput](docs/DealVerificationRevocationInput.md)
- [DeleteAccountUser200Response](docs/DeleteAccountUser200Response.md)
- [DeleteContactSearch200Response](docs/DeleteContactSearch200Response.md)
- [DeleteFavorite200Response](docs/DeleteFavorite200Response.md)
- [DepartmentAdministratorStaffRow](docs/DepartmentAdministratorStaffRow.md)
- [DepartmentAdministrators990Officer](docs/DepartmentAdministrators990Officer.md)
- [DepartmentAdministratorsAdOffice](docs/DepartmentAdministratorsAdOffice.md)
- [DepartmentAdministratorsAdProfile](docs/DepartmentAdministratorsAdProfile.md)
- [DepartmentAdministratorsAdSeat](docs/DepartmentAdministratorsAdSeat.md)
- [DepartmentAdministratorsBasis](docs/DepartmentAdministratorsBasis.md)
- [DepartmentAdministratorsScorecard](docs/DepartmentAdministratorsScorecard.md)
- [DepartmentAdministratorsScorecardGap](docs/DepartmentAdministratorsScorecardGap.md)
- [DepartmentAdministratorsScorecardPoint](docs/DepartmentAdministratorsScorecardPoint.md)
- [DepartmentAdministratorsStaffStats](docs/DepartmentAdministratorsStaffStats.md)
- [DepartmentCoachPay](docs/DepartmentCoachPay.md)
- [DepartmentCoachQuadrantPoint](docs/DepartmentCoachQuadrantPoint.md)
- [DepartmentCoachResult](docs/DepartmentCoachResult.md)
- [DepartmentCoachSeat](docs/DepartmentCoachSeat.md)
- [DepartmentCoachSeatCoach](docs/DepartmentCoachSeatCoach.md)
- [DepartmentCoachSeatSport](docs/DepartmentCoachSeatSport.md)
- [DepartmentCoachVerdict](docs/DepartmentCoachVerdict.md)
- [DepartmentCoachesBasis](docs/DepartmentCoachesBasis.md)
- [DepartmentCoachesClockRow](docs/DepartmentCoachesClockRow.md)
- [DepartmentCoachesClockRowPeopleInner](docs/DepartmentCoachesClockRowPeopleInner.md)
- [DepartmentCoachesContractClocks](docs/DepartmentCoachesContractClocks.md)
- [DepartmentCoachesPortfolioShape](docs/DepartmentCoachesPortfolioShape.md)
- [DepartmentCoachesQuadrant](docs/DepartmentCoachesQuadrant.md)
- [DepartmentCoachesResultWindow](docs/DepartmentCoachesResultWindow.md)
- [DepartmentCoachesShapeEntry](docs/DepartmentCoachesShapeEntry.md)
- [DepartmentFinancialsEadaCategory](docs/DepartmentFinancialsEadaCategory.md)
- [DepartmentFinancialsEadaCoaching](docs/DepartmentFinancialsEadaCoaching.md)
- [DepartmentFinancialsEadaLedger](docs/DepartmentFinancialsEadaLedger.md)
- [DepartmentFinancialsEadaLedgerLine](docs/DepartmentFinancialsEadaLedgerLine.md)
- [DepartmentFinancialsEadaRole](docs/DepartmentFinancialsEadaRole.md)
- [DepartmentFinancialsLedger](docs/DepartmentFinancialsLedger.md)
- [DepartmentFinancialsLedgerLine](docs/DepartmentFinancialsLedgerLine.md)
- [DepartmentFinancialsNetResult](docs/DepartmentFinancialsNetResult.md)
- [DepartmentFinancialsQuadrant](docs/DepartmentFinancialsQuadrant.md)
- [DepartmentFinancialsQuadrantPoint](docs/DepartmentFinancialsQuadrantPoint.md)
- [DepartmentFinancialsRankLine](docs/DepartmentFinancialsRankLine.md)
- [DepartmentFinancialsTrendEntry](docs/DepartmentFinancialsTrendEntry.md)
- [DepartmentFinancialsUnplottedSchool](docs/DepartmentFinancialsUnplottedSchool.md)
- [DepartmentGuaranteesAgreement](docs/DepartmentGuaranteesAgreement.md)
- [DepartmentGuaranteesAgreementOpponent](docs/DepartmentGuaranteesAgreementOpponent.md)
- [DepartmentGuaranteesCommittedSide](docs/DepartmentGuaranteesCommittedSide.md)
- [DepartmentGuaranteesFiledLine](docs/DepartmentGuaranteesFiledLine.md)
- [DepartmentGuaranteesMarket](docs/DepartmentGuaranteesMarket.md)
- [DepartmentGuaranteesMarketSide](docs/DepartmentGuaranteesMarketSide.md)
- [DepartmentGuaranteesQuadrant](docs/DepartmentGuaranteesQuadrant.md)
- [DepartmentGuaranteesQuadrantPoint](docs/DepartmentGuaranteesQuadrantPoint.md)
- [DepartmentGuaranteesSportLedger](docs/DepartmentGuaranteesSportLedger.md)
- [DepartmentGuaranteesTrendEntry](docs/DepartmentGuaranteesTrendEntry.md)
- [DepartmentOverviewDollarShares](docs/DepartmentOverviewDollarShares.md)
- [DepartmentOverviewFlowSummary](docs/DepartmentOverviewFlowSummary.md)
- [DepartmentOverviewHeadlineStat](docs/DepartmentOverviewHeadlineStat.md)
- [DepartmentOverviewNeighbour](docs/DepartmentOverviewNeighbour.md)
- [DepartmentOverviewNonReportingSchool](docs/DepartmentOverviewNonReportingSchool.md)
- [DepartmentOverviewPrivateAd](docs/DepartmentOverviewPrivateAd.md)
- [DepartmentOverviewPrivateAdComp](docs/DepartmentOverviewPrivateAdComp.md)
- [DepartmentOverviewPrivateBasis](docs/DepartmentOverviewPrivateBasis.md)
- [DepartmentOverviewPrivateCoverage](docs/DepartmentOverviewPrivateCoverage.md)
- [DepartmentOverviewPrivateDisclosure](docs/DepartmentOverviewPrivateDisclosure.md)
- [DepartmentOverviewPrivateDisclosureLine](docs/DepartmentOverviewPrivateDisclosureLine.md)
- [DepartmentOverviewPrivateResults](docs/DepartmentOverviewPrivateResults.md)
- [DepartmentOverviewPrivateSpend](docs/DepartmentOverviewPrivateSpend.md)
- [DepartmentOverviewProvenance](docs/DepartmentOverviewProvenance.md)
- [DepartmentOverviewQuadrantPoint](docs/DepartmentOverviewQuadrantPoint.md)
- [DepartmentOverviewResultsGap](docs/DepartmentOverviewResultsGap.md)
- [DepartmentOverviewResultsQuadrant](docs/DepartmentOverviewResultsQuadrant.md)
- [DepartmentOverviewShareLine](docs/DepartmentOverviewShareLine.md)
- [DepartmentOverviewTopLine](docs/DepartmentOverviewTopLine.md)
- [DepartmentOverviewUnplottedSchool](docs/DepartmentOverviewUnplottedSchool.md)
- [DepartmentSearchResult](docs/DepartmentSearchResult.md)
- [DepartmentSearchResultCollection](docs/DepartmentSearchResultCollection.md)
- [DepartmentSearchResultDepartment](docs/DepartmentSearchResultDepartment.md)
- [DepartmentSearchResultDepartmentDealsInner](docs/DepartmentSearchResultDepartmentDealsInner.md)
- [DepartmentSearchResultSportsInner](docs/DepartmentSearchResultSportsInner.md)
- [DepartmentStaffMember](docs/DepartmentStaffMember.md)
- [DepartmentStaffSchool](docs/DepartmentStaffSchool.md)
- [DeskActivityDownload](docs/DeskActivityDownload.md)
- [DeskActivityDownloadSummary](docs/DeskActivityDownloadSummary.md)
- [DeskActivityMeta](docs/DeskActivityMeta.md)
- [DeskActivityMetaPeriod](docs/DeskActivityMetaPeriod.md)
- [DeskActivityMetaSource](docs/DeskActivityMetaSource.md)
- [DeskActivityMetaSourceCoverage](docs/DeskActivityMetaSourceCoverage.md)
- [DeskActivitySummary](docs/DeskActivitySummary.md)
- [DeskActivityViewer](docs/DeskActivityViewer.md)
- [DeskAdminAccount](docs/DeskAdminAccount.md)
- [DeskAdminArtifact](docs/DeskAdminArtifact.md)
- [DeskAdminCover](docs/DeskAdminCover.md)
- [DeskAdminCoverImage](docs/DeskAdminCoverImage.md)
- [DeskAdminCoverImageResponse](docs/DeskAdminCoverImageResponse.md)
- [DeskAdminCoverImageResponseData](docs/DeskAdminCoverImageResponseData.md)
- [DeskAdminCoverImages](docs/DeskAdminCoverImages.md)
- [DeskAdminErrorsResponse](docs/DeskAdminErrorsResponse.md)
- [DeskAdminErrorsResponseErrorsInner](docs/DeskAdminErrorsResponseErrorsInner.md)
- [DeskAdminPublishResponse](docs/DeskAdminPublishResponse.md)
- [DeskAdminPublishResponseData](docs/DeskAdminPublishResponseData.md)
- [DeskAdminPublishResponseDataReport](docs/DeskAdminPublishResponseDataReport.md)
- [DeskAdminQueueResponse](docs/DeskAdminQueueResponse.md)
- [DeskAdminQueueResponseMeta](docs/DeskAdminQueueResponseMeta.md)
- [DeskAdminQueueRow](docs/DeskAdminQueueRow.md)
- [DeskAdminReport](docs/DeskAdminReport.md)
- [DeskAdminReportCover](docs/DeskAdminReportCover.md)
- [DeskAdminReportCreate](docs/DeskAdminReportCreate.md)
- [DeskAdminReportMetadata](docs/DeskAdminReportMetadata.md)
- [DeskAdminReportRequest](docs/DeskAdminReportRequest.md)
- [DeskAdminReportResponse](docs/DeskAdminReportResponse.md)
- [DeskAdminReportUpdate](docs/DeskAdminReportUpdate.md)
- [DeskAdminReportsResponse](docs/DeskAdminReportsResponse.md)
- [DeskAdminReportsResponseMeta](docs/DeskAdminReportsResponseMeta.md)
- [DeskAdminVersion](docs/DeskAdminVersion.md)
- [DeskComposition](docs/DeskComposition.md)
- [DeskFinding](docs/DeskFinding.md)
- [DeskHeadlineStat](docs/DeskHeadlineStat.md)
- [DeskHtmlFile](docs/DeskHtmlFile.md)
- [DeskQueueEngagement](docs/DeskQueueEngagement.md)
- [DeskQueueEngagementBatch](docs/DeskQueueEngagementBatch.md)
- [DeskQueueEngagementBatchMeta](docs/DeskQueueEngagementBatchMeta.md)
- [DeskQueueEngagementCoverage](docs/DeskQueueEngagementCoverage.md)
- [DeskQueueEngagementError](docs/DeskQueueEngagementError.md)
- [DeskQueueEngagementPeriod](docs/DeskQueueEngagementPeriod.md)
- [DeskReportActivity](docs/DeskReportActivity.md)
- [DeskReportActivityError](docs/DeskReportActivityError.md)
- [DeskReportActivityMeta](docs/DeskReportActivityMeta.md)
- [DeskReportArchiveResponse](docs/DeskReportArchiveResponse.md)
- [DeskReportArchiveResponseData](docs/DeskReportArchiveResponseData.md)
- [DeskReportArtifact](docs/DeskReportArtifact.md)
- [DeskReportDownloadActivity](docs/DeskReportDownloadActivity.md)
- [DeskReportDownloadActivityMeta](docs/DeskReportDownloadActivityMeta.md)
- [DeskReportFull](docs/DeskReportFull.md)
- [DeskReportFullAllOfSections](docs/DeskReportFullAllOfSections.md)
- [DeskReportOpenedResponse](docs/DeskReportOpenedResponse.md)
- [DeskReportOpenedResponseData](docs/DeskReportOpenedResponseData.md)
- [DeskReportResponse](docs/DeskReportResponse.md)
- [DeskReportSummary](docs/DeskReportSummary.md)
- [DeskReportSummaryCover](docs/DeskReportSummaryCover.md)
- [DeskReportVersion](docs/DeskReportVersion.md)
- [DeskReportsResponse](docs/DeskReportsResponse.md)
- [DeskReportsResponseMeta](docs/DeskReportsResponseMeta.md)
- [DeskRequest](docs/DeskRequest.md)
- [DeskRequestContext](docs/DeskRequestContext.md)
- [DeskRequestsResponse](docs/DeskRequestsResponse.md)
- [DestroyAdminImpersonations200Response](docs/DestroyAdminImpersonations200Response.md)
- [DirectorsCupSchool](docs/DirectorsCupSchool.md)
- [Division](docs/Division.md)
- [DivisionCollection](docs/DivisionCollection.md)
- [EarnedIncentive](docs/EarnedIncentive.md)
- [EarnedIncentiveCollection](docs/EarnedIncentiveCollection.md)
- [EarnedIncentiveFields](docs/EarnedIncentiveFields.md)
- [EarnedIncentiveFieldsTermChange](docs/EarnedIncentiveFieldsTermChange.md)
- [EarnedIncentiveInput](docs/EarnedIncentiveInput.md)
- [EditAccountUser](docs/EditAccountUser.md)
- [EditAccountUserResponse](docs/EditAccountUserResponse.md)
- [EditAdminPlayerStat](docs/EditAdminPlayerStat.md)
- [EditAdminPositionType](docs/EditAdminPositionType.md)
- [EditAdminSport](docs/EditAdminSport.md)
- [EnrichGamePostSearchesRequest](docs/EnrichGamePostSearchesRequest.md)
- [ExecutiveSearchDealUpdate](docs/ExecutiveSearchDealUpdate.md)
- [FilterPositionType](docs/FilterPositionType.md)
- [Filters](docs/Filters.md)
- [FinancialQc](docs/FinancialQc.md)
- [FinancialSearchResult](docs/FinancialSearchResult.md)
- [FinancialSearchResultCollection](docs/FinancialSearchResultCollection.md)
- [FoiaFollowUpContact](docs/FoiaFollowUpContact.md)
- [FoiaFollowUpGmailSearchHints](docs/FoiaFollowUpGmailSearchHints.md)
- [FoiaFollowUpNote](docs/FoiaFollowUpNote.md)
- [FoiaFollowUpRecentReceivedItem](docs/FoiaFollowUpRecentReceivedItem.md)
- [FoiaFollowUpReportMeta](docs/FoiaFollowUpReportMeta.md)
- [FoiaFollowUpReportResponse](docs/FoiaFollowUpReportResponse.md)
- [FoiaFollowUpReportRow](docs/FoiaFollowUpReportRow.md)
- [FoiaFollowUpRequestableData](docs/FoiaFollowUpRequestableData.md)
- [FoiaFollowUpRequestedItem](docs/FoiaFollowUpRequestedItem.md)
- [FoiaFollowupSentEventCapabilities](docs/FoiaFollowupSentEventCapabilities.md)
- [FoiaFollowupSentEventConflict](docs/FoiaFollowupSentEventConflict.md)
- [FoiaFollowupSentEventConflictCurrent](docs/FoiaFollowupSentEventConflictCurrent.md)
- [FoiaFollowupSentEventErrors](docs/FoiaFollowupSentEventErrors.md)
- [FoiaFollowupSentEventRequest](docs/FoiaFollowupSentEventRequest.md)
- [FoiaFollowupSentEventRequestCycle](docs/FoiaFollowupSentEventRequestCycle.md)
- [FoiaFollowupSentEventResponse](docs/FoiaFollowupSentEventResponse.md)
- [FoiaFollowupSentEventSnapshot](docs/FoiaFollowupSentEventSnapshot.md)
- [FoiaInboxApplyInput](docs/FoiaInboxApplyInput.md)
- [FoiaInboxApplyInputExpectedRequest](docs/FoiaInboxApplyInputExpectedRequest.md)
- [FoiaInboxApplyRequest](docs/FoiaInboxApplyRequest.md)
- [FoiaInboxApplyResponse](docs/FoiaInboxApplyResponse.md)
- [FoiaInboxApplyResponseResult](docs/FoiaInboxApplyResponseResult.md)
- [FoiaInboxApplyResponseResultFoiaRequest](docs/FoiaInboxApplyResponseResultFoiaRequest.md)
- [FoiaInboxCandidate](docs/FoiaInboxCandidate.md)
- [FoiaInboxCandidatesMeta](docs/FoiaInboxCandidatesMeta.md)
- [FoiaInboxCandidatesResponse](docs/FoiaInboxCandidatesResponse.md)
- [FoiaInboxCompensationException](docs/FoiaInboxCompensationException.md)
- [FoiaInboxEffects](docs/FoiaInboxEffects.md)
- [FoiaInboxEffectsFoiaRequest](docs/FoiaInboxEffectsFoiaRequest.md)
- [FoiaInboxErrorsResponse](docs/FoiaInboxErrorsResponse.md)
- [FoiaInboxExpectedCompensation](docs/FoiaInboxExpectedCompensation.md)
- [FoiaInboxExpectedPosition](docs/FoiaInboxExpectedPosition.md)
- [FoiaInboxExpectedRequestedItem](docs/FoiaInboxExpectedRequestedItem.md)
- [FoiaInboxLabel](docs/FoiaInboxLabel.md)
- [FoiaInboxNote](docs/FoiaInboxNote.md)
- [FoiaInboxRequestableData](docs/FoiaInboxRequestableData.md)
- [FoiaInboxRequestedItem](docs/FoiaInboxRequestedItem.md)
- [FoiaInboxSchool](docs/FoiaInboxSchool.md)
- [FoiaLabel](docs/FoiaLabel.md)
- [FoiaLabelCollection](docs/FoiaLabelCollection.md)
- [FoiaRequest](docs/FoiaRequest.md)
- [FoiaRequestCollection](docs/FoiaRequestCollection.md)
- [FoiaRequestFollowUpHistoryMeta](docs/FoiaRequestFollowUpHistoryMeta.md)
- [FoiaRequestFollowUpHistoryResponse](docs/FoiaRequestFollowUpHistoryResponse.md)
- [FoiaRequestFollowUpHistoryRow](docs/FoiaRequestFollowUpHistoryRow.md)
- [FoiaRequestedItemStatusBreakdownMeta](docs/FoiaRequestedItemStatusBreakdownMeta.md)
- [FoiaRequestedItemStatusBreakdownResponse](docs/FoiaRequestedItemStatusBreakdownResponse.md)
- [FoiaRequestedItemStatusBreakdownRow](docs/FoiaRequestedItemStatusBreakdownRow.md)
- [FoiaRequestedItemStatusTransitionRow](docs/FoiaRequestedItemStatusTransitionRow.md)
- [FoiaRequestedItemStatusTransitionsMeta](docs/FoiaRequestedItemStatusTransitionsMeta.md)
- [FoiaRequestedItemStatusTransitionsResponse](docs/FoiaRequestedItemStatusTransitionsResponse.md)
- [FoiaStatusSummaryFilters](docs/FoiaStatusSummaryFilters.md)
- [FoiaStatusSummaryFlags](docs/FoiaStatusSummaryFlags.md)
- [FoiaStatusSummaryLabel](docs/FoiaStatusSummaryLabel.md)
- [FoiaStatusSummaryMeta](docs/FoiaStatusSummaryMeta.md)
- [FoiaStatusSummaryRequest](docs/FoiaStatusSummaryRequest.md)
- [FoiaStatusSummaryRequestedItem](docs/FoiaStatusSummaryRequestedItem.md)
- [FoiaStatusSummaryResponse](docs/FoiaStatusSummaryResponse.md)
- [FoiaStatusSummaryTotals](docs/FoiaStatusSummaryTotals.md)
- [FrsExport](docs/FrsExport.md)
- [FrsExportConfig](docs/FrsExportConfig.md)
- [FrsExportsResponse](docs/FrsExportsResponse.md)
- [FrsResolveRequest](docs/FrsResolveRequest.md)
- [FrsResolvedPopulation](docs/FrsResolvedPopulation.md)
- [FrsResolvedSchool](docs/FrsResolvedSchool.md)
- [FrsSchoolSearchResponse](docs/FrsSchoolSearchResponse.md)
- [GadCohortError](docs/GadCohortError.md)
- [GadCohortSummary](docs/GadCohortSummary.md)
- [GadCohortSummaryBuyerFilters](docs/GadCohortSummaryBuyerFilters.md)
- [GadCohortSummarySellerFilters](docs/GadCohortSummarySellerFilters.md)
- [GadContractDetail](docs/GadContractDetail.md)
- [GadSchoolSummary](docs/GadSchoolSummary.md)
- [GadSchoolSummarySchool](docs/GadSchoolSummarySchool.md)
- [GadSchoolSummarySport](docs/GadSchoolSummarySport.md)
- [GadSearchResult](docs/GadSearchResult.md)
- [GadSearchResultCollection](docs/GadSearchResultCollection.md)
- [GadSearchStats](docs/GadSearchStats.md)
- [GadSummaryError](docs/GadSummaryError.md)
- [Game](docs/Game.md)
- [GameCollection](docs/GameCollection.md)
- [GameContract](docs/GameContract.md)
- [GameContractApplyResponse](docs/GameContractApplyResponse.md)
- [GameContractApplyResponseActionsValue](docs/GameContractApplyResponseActionsValue.md)
- [GameContractApplyResponseActor](docs/GameContractApplyResponseActor.md)
- [GameContractApplyResponsePdfProcessing](docs/GameContractApplyResponsePdfProcessing.md)
- [GameContractApplyResponseSourceDocument](docs/GameContractApplyResponseSourceDocument.md)
- [GameContractCollection](docs/GameContractCollection.md)
- [GameContractSeriesEntry](docs/GameContractSeriesEntry.md)
- [GameContractSeriesResponse](docs/GameContractSeriesResponse.md)
- [GameDetail](docs/GameDetail.md)
- [GameDetailAllOfGameContract](docs/GameDetailAllOfGameContract.md)
- [GamePost](docs/GamePost.md)
- [GamePostAvailabilityCollection](docs/GamePostAvailabilityCollection.md)
- [GamePostAvailabilityCollectionGroupsInner](docs/GamePostAvailabilityCollectionGroupsInner.md)
- [GamePostAvailabilityCollectionGroupsInnerPostsInner](docs/GamePostAvailabilityCollectionGroupsInnerPostsInner.md)
- [GamePostCollection](docs/GamePostCollection.md)
- [GamePostContact](docs/GamePostContact.md)
- [GamePostDetail](docs/GamePostDetail.md)
- [GamePostDetailCreatedBy](docs/GamePostDetailCreatedBy.md)
- [GamePostEnrichment](docs/GamePostEnrichment.md)
- [GamePostEnrichmentCollection](docs/GamePostEnrichmentCollection.md)
- [GamePostEnrichmentGuarantee](docs/GamePostEnrichmentGuarantee.md)
- [GamePostEnrichmentOverlap](docs/GamePostEnrichmentOverlap.md)
- [GamePostEnrichmentOverlapLineUpsInner](docs/GamePostEnrichmentOverlapLineUpsInner.md)
- [GamePostEnrichmentPostsInner](docs/GamePostEnrichmentPostsInner.md)
- [GamePostEnrichmentScheduleIntentsInner](docs/GamePostEnrichmentScheduleIntentsInner.md)
- [GamePostSearchResult](docs/GamePostSearchResult.md)
- [GamePostSearchResultCollection](docs/GamePostSearchResultCollection.md)
- [GamePostSearchResultContact](docs/GamePostSearchResultContact.md)
- [GamePostSearchResultContactCell](docs/GamePostSearchResultContactCell.md)
- [GamePostSearchResultContactEmail](docs/GamePostSearchResultContactEmail.md)
- [GamePostSearchResultContactOffice](docs/GamePostSearchResultContactOffice.md)
- [GamePostSearchResultContactsInner](docs/GamePostSearchResultContactsInner.md)
- [GamePostSearchResultGamesInner](docs/GamePostSearchResultGamesInner.md)
- [GamePostSearchResultGuarantee](docs/GamePostSearchResultGuarantee.md)
- [GamePostSearchResultOverlap](docs/GamePostSearchResultOverlap.md)
- [GamePostSearchResultOverlapLineUpsInner](docs/GamePostSearchResultOverlapLineUpsInner.md)
- [GamePostSearchResultPostsInner](docs/GamePostSearchResultPostsInner.md)
- [GamePostSearchResultPostsInnerCreatedBy](docs/GamePostSearchResultPostsInnerCreatedBy.md)
- [GamePostSearchResultScheduleIntentsInner](docs/GamePostSearchResultScheduleIntentsInner.md)
- [GameType](docs/GameType.md)
- [GameWriteFields](docs/GameWriteFields.md)
- [GeoRegion](docs/GeoRegion.md)
- [GetAccountUserActivation200Response](docs/GetAccountUserActivation200Response.md)
- [GetAccounts400Response](docs/GetAccounts400Response.md)
- [GetAccounts400ResponseOneOf](docs/GetAccounts400ResponseOneOf.md)
- [GetAdminDeskReportActivity200Response](docs/GetAdminDeskReportActivity200Response.md)
- [GetAdminGameContractSeries200Response](docs/GetAdminGameContractSeries200Response.md)
- [GetAdminInvoices422Response](docs/GetAdminInvoices422Response.md)
- [GetAdminPositionCopyOptions200Response](docs/GetAdminPositionCopyOptions200Response.md)
- [GetAdminPositionCopyOptions200ResponseSeasonsInner](docs/GetAdminPositionCopyOptions200ResponseSeasonsInner.md)
- [GetCompensationComparisons400Response](docs/GetCompensationComparisons400Response.md)
- [GetCompensationVerificationStatus200Response](docs/GetCompensationVerificationStatus200Response.md)
- [GetCompensationVerificationStatusCounts200Response](docs/GetCompensationVerificationStatusCounts200Response.md)
- [GetCompensationVerificationStatusCounts200ResponseMeta](docs/GetCompensationVerificationStatusCounts200ResponseMeta.md)
- [GetContractVerifications200Response](docs/GetContractVerifications200Response.md)
- [GetContractVerifications200ResponseMeta](docs/GetContractVerifications200ResponseMeta.md)
- [GetDealVerifications200Response](docs/GetDealVerifications200Response.md)
- [GetDealVerifications200ResponseMeta](docs/GetDealVerifications200ResponseMeta.md)
- [GetFavorites200ResponseInner](docs/GetFavorites200ResponseInner.md)
- [GetFavoritesCategories200ResponseInner](docs/GetFavoritesCategories200ResponseInner.md)
- [GetFilterOptions200Response](docs/GetFilterOptions200Response.md)
- [GetGadSearchSeasonFacets200Response](docs/GetGadSearchSeasonFacets200Response.md)
- [GetLadFilterOptions200Response](docs/GetLadFilterOptions200Response.md)
- [GetLadFilterOptions200ResponsePositionTypesInner](docs/GetLadFilterOptions200ResponsePositionTypesInner.md)
- [GetRawContractOcrText200Response](docs/GetRawContractOcrText200Response.md)
- [GetRawContractOcrText422Response](docs/GetRawContractOcrText422Response.md)
- [GetSchoolAlternateNames200Response](docs/GetSchoolAlternateNames200Response.md)
- [GetSchoolAlternateNames404Response](docs/GetSchoolAlternateNames404Response.md)
- [GetSchoolsCount200Response](docs/GetSchoolsCount200Response.md)
- [GetTeamScheduleFavorites200ResponseInner](docs/GetTeamScheduleFavorites200ResponseInner.md)
- [GetTimeZones200Response](docs/GetTimeZones200Response.md)
- [GetWireChanges200Response](docs/GetWireChanges200Response.md)
- [GuaranteeBenchmarkError](docs/GuaranteeBenchmarkError.md)
- [GuaranteeBenchmarkStats](docs/GuaranteeBenchmarkStats.md)
- [GuaranteeBenchmarkTable](docs/GuaranteeBenchmarkTable.md)
- [GuaranteeBenchmarkTier](docs/GuaranteeBenchmarkTier.md)
- [GuaranteeEconomics](docs/GuaranteeEconomics.md)
- [GuaranteeEconomicsBatch](docs/GuaranteeEconomicsBatch.md)
- [GuaranteeEconomicsBatchPair](docs/GuaranteeEconomicsBatchPair.md)
- [GuaranteeEconomicsError](docs/GuaranteeEconomicsError.md)
- [GuaranteeEconomicsSide](docs/GuaranteeEconomicsSide.md)
- [HealthCheckFailure](docs/HealthCheckFailure.md)
- [HealthCheckSuccess](docs/HealthCheckSuccess.md)
- [HideAdminDeskReportRequest](docs/HideAdminDeskReportRequest.md)
- [HumanOverrideRequest](docs/HumanOverrideRequest.md)
- [HumanOverrideRequestJobPost](docs/HumanOverrideRequestJobPost.md)
- [HumanOverrideResult](docs/HumanOverrideResult.md)
- [IdName](docs/IdName.md)
- [IncomeReport](docs/IncomeReport.md)
- [IncomeReportAttachFileConflict](docs/IncomeReportAttachFileConflict.md)
- [IncomeReportAttachedFile](docs/IncomeReportAttachedFile.md)
- [IncomeReportCollection](docs/IncomeReportCollection.md)
- [IncomeReportCreate](docs/IncomeReportCreate.md)
- [IncomeReportInput](docs/IncomeReportInput.md)
- [InvoiceReportAccount](docs/InvoiceReportAccount.md)
- [InvoiceReportResult](docs/InvoiceReportResult.md)
- [InvoiceReportRow](docs/InvoiceReportRow.md)
- [Job](docs/Job.md)
- [JobCandidate](docs/JobCandidate.md)
- [JobCollection](docs/JobCollection.md)
- [JobDepartment](docs/JobDepartment.md)
- [JobPost](docs/JobPost.md)
- [JobPostCollection](docs/JobPostCollection.md)
- [JobPostDisagreement](docs/JobPostDisagreement.md)
- [JobPostDisagreementCollection](docs/JobPostDisagreementCollection.md)
- [JobPostInterestLead](docs/JobPostInterestLead.md)
- [JobPostInterestLeadCandidate](docs/JobPostInterestLeadCandidate.md)
- [JobPostInterestLeadCollection](docs/JobPostInterestLeadCollection.md)
- [JobPostInterestLeadJob](docs/JobPostInterestLeadJob.md)
- [JobPostSalaryBenchmark](docs/JobPostSalaryBenchmark.md)
- [JobPostSalaryBenchmarkPost](docs/JobPostSalaryBenchmarkPost.md)
- [JobPostSalaryBenchmarkProvenance](docs/JobPostSalaryBenchmarkProvenance.md)
- [JobPostSalaryBenchmarkSalaryBasisNotes](docs/JobPostSalaryBenchmarkSalaryBasisNotes.md)
- [JobPostSalaryBenchmarkSample](docs/JobPostSalaryBenchmarkSample.md)
- [JobPostSalaryBenchmarkScope](docs/JobPostSalaryBenchmarkScope.md)
- [JobPostSalaryBenchmarkScopeDateWindow](docs/JobPostSalaryBenchmarkScopeDateWindow.md)
- [JobPostSalarySummary](docs/JobPostSalarySummary.md)
- [JobSchool](docs/JobSchool.md)
- [JobSport](docs/JobSport.md)
- [Link](docs/Link.md)
- [LinkCollection](docs/LinkCollection.md)
- [LinkCollection1](docs/LinkCollection1.md)
- [ListAdminFilteredGameContracts200Response](docs/ListAdminFilteredGameContracts200Response.md)
- [ListAdminFilteredGameContracts200ResponseDataInner](docs/ListAdminFilteredGameContracts200ResponseDataInner.md)
- [ListAdminGameContracts200Response](docs/ListAdminGameContracts200Response.md)
- [ListAdminRawContractsBetweenSchools200Response](docs/ListAdminRawContractsBetweenSchools200Response.md)
- [ListAdminUserCoachOptions200ResponseInner](docs/ListAdminUserCoachOptions200ResponseInner.md)
- [ListAdminUserSportOptions200Response](docs/ListAdminUserSportOptions200Response.md)
- [ListContractVerifications200Response](docs/ListContractVerifications200Response.md)
- [ListContractVerifications422Response](docs/ListContractVerifications422Response.md)
- [ListContractVerificationsQParameter](docs/ListContractVerificationsQParameter.md)
- [ListDealVerifications200Response](docs/ListDealVerifications200Response.md)
- [ListNotes200ResponseInner](docs/ListNotes200ResponseInner.md)
- [ListRawContractBuyoutInputRevisions200Response](docs/ListRawContractBuyoutInputRevisions200Response.md)
- [Logo](docs/Logo.md)
- [MassCopyPositionsRequest](docs/MassCopyPositionsRequest.md)
- [MassCopyPositionsResponse](docs/MassCopyPositionsResponse.md)
- [MassCreatePositionError](docs/MassCreatePositionError.md)
- [MassCreatePositionsRequest](docs/MassCreatePositionsRequest.md)
- [MassCreatePositionsResponse](docs/MassCreatePositionsResponse.md)
- [MassDepartPositionFailure](docs/MassDepartPositionFailure.md)
- [MassDepartPositionsRequest](docs/MassDepartPositionsRequest.md)
- [MassDepartPositionsResponse](docs/MassDepartPositionsResponse.md)
- [MassUpdateAdminCompensations200Response](docs/MassUpdateAdminCompensations200Response.md)
- [MassUpdateAdminCompensationsRequest](docs/MassUpdateAdminCompensationsRequest.md)
- [MassUpdateAdminCompensationsRequestCompensationsInner](docs/MassUpdateAdminCompensationsRequestCompensationsInner.md)
- [MassUpdateAdminRequestedItemsRequest](docs/MassUpdateAdminRequestedItemsRequest.md)
- [MassUpdatePositionRow](docs/MassUpdatePositionRow.md)
- [MassUpdatePositionsRequest](docs/MassUpdatePositionsRequest.md)
- [MassUpdatePositionsResponse](docs/MassUpdatePositionsResponse.md)
- [McpEvent](docs/McpEvent.md)
- [MergeCoach200Response](docs/MergeCoach200Response.md)
- [MergeCoachRequest](docs/MergeCoachRequest.md)
- [Meta](docs/Meta.md)
- [MultimediaDealUpdate](docs/MultimediaDealUpdate.md)
- [MultimediaDealUpdateRevSharePercent](docs/MultimediaDealUpdateRevSharePercent.md)
- [NameImageLikenessDealUpdate](docs/NameImageLikenessDealUpdate.md)
- [NcaaFinancialParticipationSummary](docs/NcaaFinancialParticipationSummary.md)
- [NcaaFinancialReportItemGroup](docs/NcaaFinancialReportItemGroup.md)
- [NcaaFinancialReportItemValue](docs/NcaaFinancialReportItemValue.md)
- [NcaaFinancialReportStatus](docs/NcaaFinancialReportStatus.md)
- [NcaaFinancialReportStatusCollection](docs/NcaaFinancialReportStatusCollection.md)
- [NcaaFinancialSourceAggregate](docs/NcaaFinancialSourceAggregate.md)
- [NcaaFinancialStat](docs/NcaaFinancialStat.md)
- [NewAccountUserResponse](docs/NewAccountUserResponse.md)
- [NewAdminPlayerStat](docs/NewAdminPlayerStat.md)
- [NewAdminPositionType](docs/NewAdminPositionType.md)
- [NewAdminSport](docs/NewAdminSport.md)
- [NewerSeasonContext](docs/NewerSeasonContext.md)
- [NewsFeed](docs/NewsFeed.md)
- [NewsFeedCollection](docs/NewsFeedCollection.md)
- [Note](docs/Note.md)
- [OutTicketingDealUpdate](docs/OutTicketingDealUpdate.md)
- [PageView](docs/PageView.md)
- [PendingContractCreated](docs/PendingContractCreated.md)
- [PendingDealCreated](docs/PendingDealCreated.md)
- [PendingGameContract](docs/PendingGameContract.md)
- [PendingGameContractCollection](docs/PendingGameContractCollection.md)
- [PendingGameContractErrorsResponse](docs/PendingGameContractErrorsResponse.md)
- [PendingGameContractReceipt](docs/PendingGameContractReceipt.md)
- [PendingGameContractReceiptOccurrence](docs/PendingGameContractReceiptOccurrence.md)
- [PendingGameContractSkip](docs/PendingGameContractSkip.md)
- [PendingGameContractSkipSkip](docs/PendingGameContractSkipSkip.md)
- [PendingGameContractState](docs/PendingGameContractState.md)
- [PendingGameContractStateReceipt](docs/PendingGameContractStateReceipt.md)
- [PendingGameContractWrite](docs/PendingGameContractWrite.md)
- [PendingGameContractWriteExpectedGamesInner](docs/PendingGameContractWriteExpectedGamesInner.md)
- [PendingGameContractWriteGameContract](docs/PendingGameContractWriteGameContract.md)
- [PersonAssignment](docs/PersonAssignment.md)
- [PlayerOption](docs/PlayerOption.md)
- [Position](docs/Position.md)
- [PositionCollection](docs/PositionCollection.md)
- [PositionDepartureRequest](docs/PositionDepartureRequest.md)
- [PositionDepartureResult](docs/PositionDepartureResult.md)
- [PositionEntry](docs/PositionEntry.md)
- [PositionSportStat](docs/PositionSportStat.md)
- [PositionType](docs/PositionType.md)
- [PositionTypeCollection](docs/PositionTypeCollection.md)
- [PositionTypeGroup](docs/PositionTypeGroup.md)
- [PositionTypeGroupOption](docs/PositionTypeGroupOption.md)
- [PositionTypesForGroupsAdminSports200Response](docs/PositionTypesForGroupsAdminSports200Response.md)
- [PositionTypesForGroupsAdminSportsRequest](docs/PositionTypesForGroupsAdminSportsRequest.md)
- [PostseasonResult](docs/PostseasonResult.md)
- [PostseasonResultCollection](docs/PostseasonResultCollection.md)
- [PostseasonResultInput](docs/PostseasonResultInput.md)
- [PouringDealUpdate](docs/PouringDealUpdate.md)
- [PredictBody](docs/PredictBody.md)
- [PredictFailure](docs/PredictFailure.md)
- [PredictSuccess](docs/PredictSuccess.md)
- [PrefillAdminInvoice422Response](docs/PrefillAdminInvoice422Response.md)
- [PreviewAdminCoachContractsRequestImport](docs/PreviewAdminCoachContractsRequestImport.md)
- [PublishAdminDeskReportRequest](docs/PublishAdminDeskReportRequest.md)
- [PublishPendingContractCompensation](docs/PublishPendingContractCompensation.md)
- [PublishPendingContractCompensationBaseSalary](docs/PublishPendingContractCompensationBaseSalary.md)
- [PublishPendingContractCompensationOneTimeBonus](docs/PublishPendingContractCompensationOneTimeBonus.md)
- [PublishPendingContractRequest](docs/PublishPendingContractRequest.md)
- [PublishPendingContractRequestContractTerms](docs/PublishPendingContractRequestContractTerms.md)
- [PublishPendingDealRequest](docs/PublishPendingDealRequest.md)
- [PublishPendingDealRequestDeal](docs/PublishPendingDealRequestDeal.md)
- [PublishPendingDealRequestDealDetail](docs/PublishPendingDealRequestDealDetail.md)
- [PublishPendingGameContractRequest](docs/PublishPendingGameContractRequest.md)
- [PublishPendingGameContractRequestOccurrencesInner](docs/PublishPendingGameContractRequestOccurrencesInner.md)
- [PublishedContract](docs/PublishedContract.md)
- [PublishedContractAllOfCompensations](docs/PublishedContractAllOfCompensations.md)
- [QuadrantUnplottedSchool](docs/QuadrantUnplottedSchool.md)
- [QueueAdminPlayerStatsExport202Response](docs/QueueAdminPlayerStatsExport202Response.md)
- [RawContract](docs/RawContract.md)
- [RawContractBackTo](docs/RawContractBackTo.md)
- [RawContractBuyoutInputRevision](docs/RawContractBuyoutInputRevision.md)
- [RawContractBuyoutInputs](docs/RawContractBuyoutInputs.md)
- [RawContractCollection](docs/RawContractCollection.md)
- [RawContractDealInfo](docs/RawContractDealInfo.md)
- [RawContractTerms](docs/RawContractTerms.md)
- [RawContractUploaded](docs/RawContractUploaded.md)
- [RecalculateAdminSystemSettingLatestSalaries202Response](docs/RecalculateAdminSystemSettingLatestSalaries202Response.md)
- [ReconciliationCoach](docs/ReconciliationCoach.md)
- [ReconciliationIncluded](docs/ReconciliationIncluded.md)
- [ReconciliationPagination](docs/ReconciliationPagination.md)
- [ReconciliationPosition](docs/ReconciliationPosition.md)
- [ReconciliationPositionCollection](docs/ReconciliationPositionCollection.md)
- [ReconciliationPositionType](docs/ReconciliationPositionType.md)
- [ReconciliationSchool](docs/ReconciliationSchool.md)
- [ReconciliationSport](docs/ReconciliationSport.md)
- [RecordPositionEntry](docs/RecordPositionEntry.md)
- [RecruitingBudgetEntry](docs/RecruitingBudgetEntry.md)
- [RecruitingChartData](docs/RecruitingChartData.md)
- [RecruitingConferenceEntry](docs/RecruitingConferenceEntry.md)
- [RecruitingPositionEntry](docs/RecruitingPositionEntry.md)
- [RegenerateRawContractOcrText200Response](docs/RegenerateRawContractOcrText200Response.md)
- [RegenerateRawContractPdf200Response](docs/RegenerateRawContractPdf200Response.md)
- [RemoteJobPost](docs/RemoteJobPost.md)
- [ReplacePendingRequestedItemRiNoteRequest](docs/ReplacePendingRequestedItemRiNoteRequest.md)
- [ReplacePendingRequestedItemRiNoteRequestRiNote](docs/ReplacePendingRequestedItemRiNoteRequestRiNote.md)
- [RequestedItem](docs/RequestedItem.md)
- [RequestedItemCollection](docs/RequestedItemCollection.md)
- [RequestedItemNote](docs/RequestedItemNote.md)
- [RequestedItemNoteInput](docs/RequestedItemNoteInput.md)
- [RequestedItemNoteInputRiNote](docs/RequestedItemNoteInputRiNote.md)
- [RequestedItemNoteResponse](docs/RequestedItemNoteResponse.md)
- [RequestedItemReviewContext](docs/RequestedItemReviewContext.md)
- [RequestedItemReviewContextDocument](docs/RequestedItemReviewContextDocument.md)
- [RequestedItemReviewContextFoiaRequest](docs/RequestedItemReviewContextFoiaRequest.md)
- [RequestedItemReviewContextRequestedItem](docs/RequestedItemReviewContextRequestedItem.md)
- [RoleOption](docs/RoleOption.md)
- [RunAdminScraperRequest](docs/RunAdminScraperRequest.md)
- [RunningJob](docs/RunningJob.md)
- [SalarySiteAssociation](docs/SalarySiteAssociation.md)
- [SalarySiteAssociationsMeta](docs/SalarySiteAssociationsMeta.md)
- [SalarySiteAssociationsResponse](docs/SalarySiteAssociationsResponse.md)
- [ScheduleGridAvailableSchoolPost](docs/ScheduleGridAvailableSchoolPost.md)
- [ScheduleGridAvailableSchoolRow](docs/ScheduleGridAvailableSchoolRow.md)
- [ScheduleGridAvailableSchools](docs/ScheduleGridAvailableSchools.md)
- [ScheduleGridGame](docs/ScheduleGridGame.md)
- [ScheduleGridOnboarding](docs/ScheduleGridOnboarding.md)
- [ScheduleGridScheduleIntent](docs/ScheduleGridScheduleIntent.md)
- [ScheduleGridScheduleTournament](docs/ScheduleGridScheduleTournament.md)
- [ScheduleGridSchool](docs/ScheduleGridSchool.md)
- [ScheduleGridView](docs/ScheduleGridView.md)
- [ScheduleIntentDetail](docs/ScheduleIntentDetail.md)
- [ScheduleTournamentDetail](docs/ScheduleTournamentDetail.md)
- [ScheduleUpdate](docs/ScheduleUpdate.md)
- [ScheduleUpdateCollection](docs/ScheduleUpdateCollection.md)
- [SchedulingContact](docs/SchedulingContact.md)
- [SchedulingContactConference](docs/SchedulingContactConference.md)
- [SchedulingContactPerson](docs/SchedulingContactPerson.md)
- [SchedulingContactSchool](docs/SchedulingContactSchool.md)
- [SchedulingContactsResponse](docs/SchedulingContactsResponse.md)
- [SchedulingMessage](docs/SchedulingMessage.md)
- [SchedulingMessageCreate](docs/SchedulingMessageCreate.md)
- [SchedulingMessageCreateSchedulingMessage](docs/SchedulingMessageCreateSchedulingMessage.md)
- [School](docs/School.md)
- [SchoolCollection](docs/SchoolCollection.md)
- [SchoolContractEntry](docs/SchoolContractEntry.md)
- [SchoolDepartmentAdministrators](docs/SchoolDepartmentAdministrators.md)
- [SchoolDepartmentCoaches](docs/SchoolDepartmentCoaches.md)
- [SchoolDepartmentFinancials](docs/SchoolDepartmentFinancials.md)
- [SchoolDepartmentGuarantees](docs/SchoolDepartmentGuarantees.md)
- [SchoolDepartmentGuaranteesSchool](docs/SchoolDepartmentGuaranteesSchool.md)
- [SchoolDepartmentOverview](docs/SchoolDepartmentOverview.md)
- [SchoolDepartmentOverviewConference](docs/SchoolDepartmentOverviewConference.md)
- [SchoolDepartmentOverviewSchool](docs/SchoolDepartmentOverviewSchool.md)
- [SchoolFinancialDetail](docs/SchoolFinancialDetail.md)
- [SchoolFinancialDetailGroup](docs/SchoolFinancialDetailGroup.md)
- [SchoolFinancialDetailSibling](docs/SchoolFinancialDetailSibling.md)
- [SchoolFinancialDetailSport](docs/SchoolFinancialDetailSport.md)
- [SchoolFinancialGroup](docs/SchoolFinancialGroup.md)
- [SchoolFinancialSummary](docs/SchoolFinancialSummary.md)
- [SchoolGameContractsResponse](docs/SchoolGameContractsResponse.md)
- [SchoolGroupShow](docs/SchoolGroupShow.md)
- [SchoolInfo](docs/SchoolInfo.md)
- [SchoolNoComp](docs/SchoolNoComp.md)
- [SchoolNoSeason](docs/SchoolNoSeason.md)
- [SchoolSportSeason](docs/SchoolSportSeason.md)
- [SchoolSportSection](docs/SchoolSportSection.md)
- [SchoolWLChartPoint](docs/SchoolWLChartPoint.md)
- [Scraper](docs/Scraper.md)
- [ScraperArgDef](docs/ScraperArgDef.md)
- [Season](docs/Season.md)
- [SeasonCollection](docs/SeasonCollection.md)
- [SeasonRecordUpdate](docs/SeasonRecordUpdate.md)
- [SendAdminInvoiceRequest](docs/SendAdminInvoiceRequest.md)
- [SnapshotIncomeReport](docs/SnapshotIncomeReport.md)
- [Sport](docs/Sport.md)
- [SportCollection](docs/SportCollection.md)
- [SportCompensationRankings](docs/SportCompensationRankings.md)
- [SportCompensationRankingsSchoolsInner](docs/SportCompensationRankingsSchoolsInner.md)
- [SportCompensationResponse](docs/SportCompensationResponse.md)
- [SportCompensationSubdivision](docs/SportCompensationSubdivision.md)
- [SportOption](docs/SportOption.md)
- [State](docs/State.md)
- [Subdivision](docs/Subdivision.md)
- [SubdivisionCollection](docs/SubdivisionCollection.md)
- [Subscription](docs/Subscription.md)
- [SubscriptionAcceptance](docs/SubscriptionAcceptance.md)
- [SubscriptionAcceptanceErrors](docs/SubscriptionAcceptanceErrors.md)
- [SubscriptionChangeHistoryChange](docs/SubscriptionChangeHistoryChange.md)
- [SubscriptionChangeHistoryEntry](docs/SubscriptionChangeHistoryEntry.md)
- [SubscriptionChangeHistoryPage](docs/SubscriptionChangeHistoryPage.md)
- [SubscriptionChangeHistoryPageMeta](docs/SubscriptionChangeHistoryPageMeta.md)
- [SubscriptionCollection](docs/SubscriptionCollection.md)
- [SubscriptionTypeSummary](docs/SubscriptionTypeSummary.md)
- [SubscriptionYear](docs/SubscriptionYear.md)
- [SubscriptionYearInvoicesInner](docs/SubscriptionYearInvoicesInner.md)
- [SwapContractRawContracts200Response](docs/SwapContractRawContracts200Response.md)
- [SwapContractRawContracts200ResponseContractsInner](docs/SwapContractRawContracts200ResponseContractsInner.md)
- [SwapContractRawContractsRequest](docs/SwapContractRawContractsRequest.md)
- [SystemSetting](docs/SystemSetting.md)
- [Tag](docs/Tag.md)
- [TeamScheduleCoaches](docs/TeamScheduleCoaches.md)
- [TeamScheduleCoachesCoachesInner](docs/TeamScheduleCoachesCoachesInner.md)
- [TeamScheduleCoachesHeadCoachesInnerInner](docs/TeamScheduleCoachesHeadCoachesInnerInner.md)
- [TeamScheduleCoachesSeasonsInner](docs/TeamScheduleCoachesSeasonsInner.md)
- [TeamScheduleContact](docs/TeamScheduleContact.md)
- [TeamScheduleDetail](docs/TeamScheduleDetail.md)
- [TeamScheduleDetailGame](docs/TeamScheduleDetailGame.md)
- [TeamScheduleDetailHeadCoach](docs/TeamScheduleDetailHeadCoach.md)
- [TeamScheduleDetailSchool](docs/TeamScheduleDetailSchool.md)
- [TeamScheduleDetailSeason](docs/TeamScheduleDetailSeason.md)
- [TeamScheduleDetailSport](docs/TeamScheduleDetailSport.md)
- [TeamScheduleFavoriteDetail](docs/TeamScheduleFavoriteDetail.md)
- [TeamScheduleFavoriteEntry](docs/TeamScheduleFavoriteEntry.md)
- [TeamScheduleGamePosts](docs/TeamScheduleGamePosts.md)
- [TeamScheduleGamePostsGamePostsInner](docs/TeamScheduleGamePostsGamePostsInner.md)
- [TeamScheduleNote](docs/TeamScheduleNote.md)
- [TeamScheduleOverlap](docs/TeamScheduleOverlap.md)
- [TeamScheduleOverlapTeamGamesInner](docs/TeamScheduleOverlapTeamGamesInner.md)
- [TeamSchedulePlayerData](docs/TeamSchedulePlayerData.md)
- [TeamSchedulePlayerDataRecruitsInner](docs/TeamSchedulePlayerDataRecruitsInner.md)
- [TeamSchedulePlayerDataReturningPct](docs/TeamSchedulePlayerDataReturningPct.md)
- [TeamSchedulePlayerDataReturningPlayersInner](docs/TeamSchedulePlayerDataReturningPlayersInner.md)
- [TeamSchedulePlayerDataTransfersInner](docs/TeamSchedulePlayerDataTransfersInner.md)
- [TeamScheduleRecentContract](docs/TeamScheduleRecentContract.md)
- [TeamScheduleSchedule](docs/TeamScheduleSchedule.md)
- [TeamScheduleScheduleGamesInner](docs/TeamScheduleScheduleGamesInner.md)
- [TeamScheduleSearchResult](docs/TeamScheduleSearchResult.md)
- [TeamScheduleSearchResultAwayContracts](docs/TeamScheduleSearchResultAwayContracts.md)
- [TeamScheduleSearchResultCollection](docs/TeamScheduleSearchResultCollection.md)
- [TeamScheduleSearchResultHomeContracts](docs/TeamScheduleSearchResultHomeContracts.md)
- [TeamSeasonResult](docs/TeamSeasonResult.md)
- [TeamSeasonResultCollection](docs/TeamSeasonResultCollection.md)
- [TeamSeasonResultInput](docs/TeamSeasonResultInput.md)
- [TicketingDealUpdate](docs/TicketingDealUpdate.md)
- [TimeOfYearOption](docs/TimeOfYearOption.md)
- [TimeZoneOption](docs/TimeZoneOption.md)
- [TournamentRound](docs/TournamentRound.md)
- [TournamentRoundCollection](docs/TournamentRoundCollection.md)
- [TrademarkDealUpdate](docs/TrademarkDealUpdate.md)
- [TravelDealUpdate](docs/TravelDealUpdate.md)
- [UnauthorizedError](docs/UnauthorizedError.md)
- [UnknownRansackConditionError](docs/UnknownRansackConditionError.md)
- [UnknownRansackConditionErrorErrors](docs/UnknownRansackConditionErrorErrors.md)
- [UnprocessableEntity](docs/UnprocessableEntity.md)
- [UnstractRawContractPdfTextRequest](docs/UnstractRawContractPdfTextRequest.md)
- [UpdateAccountUserActivation200Response](docs/UpdateAccountUserActivation200Response.md)
- [UpdateAccountUserActivationRequest](docs/UpdateAccountUserActivationRequest.md)
- [UpdateAccountUserActivationRequestUser](docs/UpdateAccountUserActivationRequestUser.md)
- [UpdateAccountUserRequest](docs/UpdateAccountUserRequest.md)
- [UpdateAccountUserRequestUser](docs/UpdateAccountUserRequestUser.md)
- [UpdateAdminAvatarsRequestAvatar](docs/UpdateAdminAvatarsRequestAvatar.md)
- [UpdateAdminConferencesRequest](docs/UpdateAdminConferencesRequest.md)
- [UpdateAdminConferencesRequestConference](docs/UpdateAdminConferencesRequestConference.md)
- [UpdateAdminConferenceshipsRequest](docs/UpdateAdminConferenceshipsRequest.md)
- [UpdateAdminConferenceshipsRequestConferenceship](docs/UpdateAdminConferenceshipsRequestConferenceship.md)
- [UpdateAdminContractRequestRawContract](docs/UpdateAdminContractRequestRawContract.md)
- [UpdateAdminDealRequest](docs/UpdateAdminDealRequest.md)
- [UpdateAdminDealRequestDeal](docs/UpdateAdminDealRequestDeal.md)
- [UpdateAdminDealRequestDealRawContractAttributes](docs/UpdateAdminDealRequestDealRawContractAttributes.md)
- [UpdateAdminDealStatusRequest](docs/UpdateAdminDealStatusRequest.md)
- [UpdateAdminDealStatusRequestDealStatus](docs/UpdateAdminDealStatusRequestDealStatus.md)
- [UpdateAdminDeskRequest200Response](docs/UpdateAdminDeskRequest200Response.md)
- [UpdateAdminDeskRequest200ResponseData](docs/UpdateAdminDeskRequest200ResponseData.md)
- [UpdateAdminDeskRequestRequest](docs/UpdateAdminDeskRequestRequest.md)
- [UpdateAdminFavoritesRequest](docs/UpdateAdminFavoritesRequest.md)
- [UpdateAdminFavoritesRequestFavorite](docs/UpdateAdminFavoritesRequestFavorite.md)
- [UpdateAdminFoiaContactRequest](docs/UpdateAdminFoiaContactRequest.md)
- [UpdateAdminFoiaContactRequestFoiaContact](docs/UpdateAdminFoiaContactRequestFoiaContact.md)
- [UpdateAdminFoiaLabelRequest](docs/UpdateAdminFoiaLabelRequest.md)
- [UpdateAdminFoiaLabelRequestFoiaLabel](docs/UpdateAdminFoiaLabelRequestFoiaLabel.md)
- [UpdateAdminFoiaRequestCoachesRequest](docs/UpdateAdminFoiaRequestCoachesRequest.md)
- [UpdateAdminFoiaRequestCoachesRequestFoiaRequest](docs/UpdateAdminFoiaRequestCoachesRequestFoiaRequest.md)
- [UpdateAdminFoiaRequestFinancialsRequest](docs/UpdateAdminFoiaRequestFinancialsRequest.md)
- [UpdateAdminFoiaRequestFinancialsRequestFoiaRequest](docs/UpdateAdminFoiaRequestFinancialsRequestFoiaRequest.md)
- [UpdateAdminFoiaRequestGamesRequest](docs/UpdateAdminFoiaRequestGamesRequest.md)
- [UpdateAdminFoiaRequestGamesRequestFoiaRequest](docs/UpdateAdminFoiaRequestGamesRequestFoiaRequest.md)
- [UpdateAdminGameContractRequestGameContractHomeSchoolId](docs/UpdateAdminGameContractRequestGameContractHomeSchoolId.md)
- [UpdateAdminNoteRequest](docs/UpdateAdminNoteRequest.md)
- [UpdateAdminNoteRequestNote](docs/UpdateAdminNoteRequestNote.md)
- [UpdateAdminRankingsRequest](docs/UpdateAdminRankingsRequest.md)
- [UpdateAdminRankingsRequestSchoolValue](docs/UpdateAdminRankingsRequestSchoolValue.md)
- [UpdateAdminRequestedItemRequest](docs/UpdateAdminRequestedItemRequest.md)
- [UpdateAdminRequestedItemRequestRequestedItem](docs/UpdateAdminRequestedItemRequestRequestedItem.md)
- [UpdateAdminSchoolGroupRequest](docs/UpdateAdminSchoolGroupRequest.md)
- [UpdateAdminSchoolNamesRequest](docs/UpdateAdminSchoolNamesRequest.md)
- [UpdateAdminSchoolNamesRequestSchoolName](docs/UpdateAdminSchoolNamesRequestSchoolName.md)
- [UpdateAdminSeasonStatsRequest](docs/UpdateAdminSeasonStatsRequest.md)
- [UpdateAdminSeasonStatsRequestSeason](docs/UpdateAdminSeasonStatsRequestSeason.md)
- [UpdateAdminSystemSettingRequest](docs/UpdateAdminSystemSettingRequest.md)
- [UpdateAdminSystemSettingRequestSystemSetting](docs/UpdateAdminSystemSettingRequestSystemSetting.md)
- [UpdateAdminUploadRequest](docs/UpdateAdminUploadRequest.md)
- [UpdateAdminUploadRequestUpload](docs/UpdateAdminUploadRequestUpload.md)
- [UpdateAdminUserRequest](docs/UpdateAdminUserRequest.md)
- [UpdateAdminUserRequestUser](docs/UpdateAdminUserRequestUser.md)
- [UpdateAdminVendorsRequest](docs/UpdateAdminVendorsRequest.md)
- [UpdateAdminVendorsRequestVendor](docs/UpdateAdminVendorsRequestVendor.md)
- [UpdateContactVerificationRequest](docs/UpdateContactVerificationRequest.md)
- [UpdateContactVerificationRequestContact](docs/UpdateContactVerificationRequestContact.md)
- [UpdateContractRequest](docs/UpdateContractRequest.md)
- [UpdateContractRequestContractableTypeEnum](docs/UpdateContractRequestContractableTypeEnum.md)
- [UpdateDeal403Response](docs/UpdateDeal403Response.md)
- [UpdateDeal422Response](docs/UpdateDeal422Response.md)
- [UpdateDealRequest](docs/UpdateDealRequest.md)
- [UpdateDealRequestDeal](docs/UpdateDealRequestDeal.md)
- [UpdateDealRequestDealDetail](docs/UpdateDealRequestDealDetail.md)
- [UpdateFavorite200Response](docs/UpdateFavorite200Response.md)
- [UpdateFavoriteRequest](docs/UpdateFavoriteRequest.md)
- [UpdateFavoritesCategoryRequest](docs/UpdateFavoritesCategoryRequest.md)
- [UpdateFoiaRequestRequest](docs/UpdateFoiaRequestRequest.md)
- [UpdateFoiaRequestRequestFoiaRequest](docs/UpdateFoiaRequestRequestFoiaRequest.md)
- [UpdateFoiaRequestRequestFoiaRequestFoiaNotesAttributesInner](docs/UpdateFoiaRequestRequestFoiaRequestFoiaNotesAttributesInner.md)
- [UpdateFoiaRequestRequestFoiaRequestSchoolFoiaNotesAttributesInner](docs/UpdateFoiaRequestRequestFoiaRequestSchoolFoiaNotesAttributesInner.md)
- [UpdateGamePostSearchRequest](docs/UpdateGamePostSearchRequest.md)
- [UpdateGamePostSearchRequestGamePost](docs/UpdateGamePostSearchRequestGamePost.md)
- [UpdateNoteRequest](docs/UpdateNoteRequest.md)
- [UpdatePasswordReset200Response](docs/UpdatePasswordReset200Response.md)
- [UpdatePasswordResetRequest](docs/UpdatePasswordResetRequest.md)
- [UpdatePasswordResetRequestUser](docs/UpdatePasswordResetRequestUser.md)
- [UpdatePlayerRequest](docs/UpdatePlayerRequest.md)
- [UpdatePlayerRequestPlayer](docs/UpdatePlayerRequestPlayer.md)
- [UpdateRawContractBuyoutInputs422Response](docs/UpdateRawContractBuyoutInputs422Response.md)
- [UpdateRawContractContractTerms422Response](docs/UpdateRawContractContractTerms422Response.md)
- [UpdateRawContractSchoolRequest](docs/UpdateRawContractSchoolRequest.md)
- [UpdateScheduleIntentRequest](docs/UpdateScheduleIntentRequest.md)
- [UpdateScheduleIntentRequestScheduleIntent](docs/UpdateScheduleIntentRequestScheduleIntent.md)
- [UpdateSchoolGroupRequest](docs/UpdateSchoolGroupRequest.md)
- [UpdateSchoolGroupRequestSchoolGroup](docs/UpdateSchoolGroupRequestSchoolGroup.md)
- [UpdateSubscriptionAcceptanceRequest](docs/UpdateSubscriptionAcceptanceRequest.md)
- [UpdateSubscriptionAcceptanceRequestSubscription](docs/UpdateSubscriptionAcceptanceRequestSubscription.md)
- [UpdateSubscriptionRequest](docs/UpdateSubscriptionRequest.md)
- [UpdateSubscriptionRequestSubscription](docs/UpdateSubscriptionRequestSubscription.md)
- [UpdateSubscriptionRequestSubscriptionSubscriptionYearsAttributesInner](docs/UpdateSubscriptionRequestSubscriptionSubscriptionYearsAttributesInner.md)
- [UpdateTeamScheduleFavoriteRequest](docs/UpdateTeamScheduleFavoriteRequest.md)
- [UpdateUserRequest](docs/UpdateUserRequest.md)
- [UpdateUserRequestUser](docs/UpdateUserRequestUser.md)
- [UpdateVerifiedAdminDealRequest](docs/UpdateVerifiedAdminDealRequest.md)
- [UpdateVerifiedAdminDealRequestDeal](docs/UpdateVerifiedAdminDealRequestDeal.md)
- [UploadDetail](docs/UploadDetail.md)
- [UploadItem](docs/UploadItem.md)
- [UploadsResponse](docs/UploadsResponse.md)
- [UpsertTeamScheduleNoteRequest](docs/UpsertTeamScheduleNoteRequest.md)
- [User](docs/User.md)
- [UserActivitySummary](docs/UserActivitySummary.md)
- [UserActivitySummaryCollection](docs/UserActivitySummaryCollection.md)
- [UserCollection](docs/UserCollection.md)
- [UserRequest](docs/UserRequest.md)
- [UserRequestCollection](docs/UserRequestCollection.md)
- [UserScheduleSportsInner](docs/UserScheduleSportsInner.md)
- [ValidateAdminDeskReport200Response](docs/ValidateAdminDeskReport200Response.md)
- [ValidateAdminDeskReportRequest](docs/ValidateAdminDeskReportRequest.md)
- [Vendor](docs/Vendor.md)
- [VendorCollection](docs/VendorCollection.md)
- [VerifyOtpCode200Response](docs/VerifyOtpCode200Response.md)
- [VerifyOtpCodeRequest](docs/VerifyOtpCodeRequest.md)
- [VerifyUserIntercollegiateAccess200Response](docs/VerifyUserIntercollegiateAccess200Response.md)
- [VideoDealUpdate](docs/VideoDealUpdate.md)
- [VideoEntry](docs/VideoEntry.md)
- [WireChange](docs/WireChange.md)
- [WireChangeCoach](docs/WireChangeCoach.md)
- [WireChangeSchool](docs/WireChangeSchool.md)

### Authorization


Authentication schemes defined for the API:
<a id="ApiKey"></a>
#### ApiKey


- **Type**: API key
- **API key parameter name**: `Authorization`
- **Location**: HTTP header
<a id="Oauth2-application"></a>
#### Oauth2 application


- **Type**: OAuth
- **Flow**: application
- **Authorization URL**: 
- **Scopes**: N/A

## About

This TypeScript SDK client supports the [Fetch API](https://fetch.spec.whatwg.org/)
and is automatically generated by the
[OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `1.55.31`
- Package version: `1.55.31`
- Generator version: `7.19.0`
- Build package: `org.openapitools.codegen.languages.TypeScriptFetchClientCodegen`

The generated npm module supports the following:

- Environments
  * Node.js
  * Webpack
  * Browserify
- Language levels
  * ES5 - you must have a Promises/A+ library installed
  * ES6
- Module systems
  * CommonJS
  * ES6 module system


## Development

### Building

To build the TypeScript source code, you need to have Node.js and npm installed.
After cloning the repository, navigate to the project directory and run:

```bash
npm install
npm run build
```

### Publishing

Once you've built the package, you can publish it to npm:

```bash
npm publish
```

## License

[]()
