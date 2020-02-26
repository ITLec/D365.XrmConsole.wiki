Welcome to the D365.XrmConsole wiki!

1- To know all the forms which are using specific javascript library?
retrieveall systemform  "formid,name,objecttypecode" "formxml=%itlec_/js/f1_workorder.js%" 

2- To Retrieve All Workflows/business rules which are associated with entity:

-con ConnectionName --retrieveall workflow "workflowid,name,primaryentity,category,statecode,type,ismanaged" "xaml!=%f1_%&primaryentity=account"--saveexcel



3- Copy solution from one organization to another:-
-con FromConnectionName --esr custombusinessrule FileName #-con ToConnectionName --isr FileName 

4- Copy Solutions Component from one solution to another
-con ConnectionName --copysolutioncomponents FromSolutionUniqueName ToSolutionUniqueName 

5- Copy Workflow from one enviroment to another.
-con FromConnectionName -con2 ToConnectionName --copyprocess "3c31d5ae-dc36-4bb4-b027-4ed35f9b3061" AllWorkFlowsBusinessRules

6- Get all Field Mappins, which are existed in ENV1 and not existed in ENV2
-con ENV1 -con2 ENV2 --comparemappingfield "_" --saveexcel

7- Execute Action
-con ENV --executeaction actionName "param1Name=er(EN/GUID),param2Name=Str,param3Name=date(Date),param4Name=int(5),param5Name=dec(1.1)"

8- Get Next Business Date
-con ENV -getnextbusinessdate "calendarGuid" DateFormate(yyyymmdd) NumberOfDays
Example:-
-getnextbusinessdate "237bdf3a-f576-e911-a2c4-005056895d72" 20190530 4

9- Retrieve Workflow Info and Parameters in case action
--workflowinfo WorkflowGuid

10- Text to Image
-texttoimage  generatedImagePath, text, textColor, backgroundColor, fontSize, padding, fontName

11- Set CRM Logo to Text Image command
-texttoimage "C:\DeleteME\image6.png" "ITXrm Dev" "bf0000" "fffcf7" 35 10 Arial -themeimage "C:\DeleteME\image6.png" DeleteMe

12- Compare 2 entities attribute metadata

-con itlecdev -con2 itlecdev --compareattributemetadata itlec_asset itlec_assetupdaterequest itlec

13- Retrive audit history by entity name & action number (Delete=3)

-nl con conName -nl audithistory dxc_contract 3

14- Restore Delete Entity By Audit ID
-nl con conName -nl restoreauditentity "99717528-66c2-e911-a2d9-005056891db5" 

15- Search inside all the deleted entities
-nl con itlecConnection -nl retrievealldeletedentity itlec_contract "itlec_name=Contract"

16- Kill Process in Remote Server
-nl con itlecConnection -nl pstool pskill "{itlecdevcrmcmdcon}" devenv

17- Query Services in Remote Server
pstool psservice "{itlecdevcrmcmdcon}" "query crm"

18- Start/ Stop service (start/stop)
pstool psservice "{itlecdevcrmcmdcon}" "start MSCRMAsyncService"

19- Run cmd for remote server
pstool psexec "{itlecdevcrmcmdcon}" "cmd.exe \k msg * Please close KWS"

20- Copy data from one field to another, in the below example we will replace firstname & lastname with each other:-
-nl con itlecCon -nl con2 itlecCon -nl copydatafromonefieldtoanotherfield "contact" contact "4dc45ff4-d42d-e911-a2c0-005056895d72"  "4dc45ff4-d42d-e911-a2c0-005056895d72" "lastname=>firstname,firstname=>lastname"

21- Download SDK Tools:-
-nl downloadsdktools "C:\\downloadPath"

22- Extract Solution to files:-
solutionpackagerextract "C:\SolutionFilePath.zip" "C:\ExtractionFolder"
23- Register Assembly (IsolationMode 1= none, 2 = sandbox):-
registerassembly "C:\PluginFilePath.dll" SolutionName IsolationMode(2)

24- http://www.itlec.com/2020/02/register-plugins-by-using-itlec-console-script.html