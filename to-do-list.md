`USE TimeOff`
`GO`

`--timeline: we are hoping to have this up and running for Fall 2018`

`/*`
`to-do list`
`----------------------------------------------------------------`

`DB Re-engieering`
`-- (this is probably the most complicated part of this update)`
`-- we'll (probably) need to replace TimeOffRequest.CourseID with a new join table e.g. TimeOffRequestCourse`
`---- ...because the pre-clinical includes multiple courses at the same time, instead of just one at a time as the TimeOff was designed for clinical`
`-- we'll need to search all the code (and stored procs, etc?) for places where we are using CourseID and figure out how to replace it`

`Instructions page (Default.aspx)`
`-- we will need text from them for what should appear`
`-- show clinical and/or basic science instructions based on...`
`---- does the student have any clinical schedules?  (if so, show the clinical instructions)`
`---- are any of the student's basic science sessions in the future? (if so, show the basic science instructions - we may show both)`
`-- we will need to update the instructions page to require logon (it is currently anonymous)`

`Contacts page (coords.aspx)`
`-- basic science courses need to show up in the drop-down`
`-- we could add these individuals as a "data update":`
`---- Carrie Bernat(01168842), Kathy Foss(00048563): [1673] MED:8121 CAPS I, [1674] MED:8122 MAS I, [1793] MED:8123 Foundations, [1833] ACB:8101 Medical Gross Anatomy, [2080] MED:8124 MOHD I`
`---- Laina Edwards(00664698), Kim Crist(00101966): [1693] MED:8131 CAPS II, [1695] MED:8132 MAS II, [2081] MED:8133 MOHD II, [2082] MED:8134 MOHD III`
`---- Billie Ruden(00199787), Kris Dawkins(00058707): [1694] MED:8221 CAPS III, [1696] MED:8222 MAS III, [2078] MED:8223 MOHD IV, [2079] MED:8224 MOHD Keystone`

`Student's Request page (EnterRequests.aspx)`
`-- (to get to this page, you need to go to the Admin tab and use Log In as Student)`
`-- this page will need to be re-engineered to handle multiple courses instead of just a single course`
`-- look up pre-clinical (and/or existing clinical) from date (see query below)`
`-- display the session and facilitator info on the confirmation (but not the facilitator's contact info)`
`-- two new db columns: e.g. TimeOffRequest.AdditionalInfoStudent and .AdditionalInfoAdmin (they can probably be varchar(max))`
`---- load these with the session and facilitator info when we insert a pre-clinical request`
`---- basically the same info in both of these, except: include the facilitator's contact info only in the "Admin" version`
`-- include AdditionalInfoAdmin in the email that goes out when a request is entered`

`View Requests page (reports.aspx)`
`-- include AdditionalInfoAdmin or AdditionalInfoStudent in the "details" pop-up, with a separate title (if present)`
`---- "Student" version when the logged-in user is a student, otherwise "Admin" version (for contacts, admins, developers, etc)`
`-- the column that shows the course may have multiple courses to display now`

`Remove/Replace the term "Clerkship"`
`-- page header (remove)`
`-- View Requests column header ("Course(s)" instead)`
`-- Student's Request page (fieldset legend and confirmation - "Course(s)" instead)`
`*/`




`/*`
`--example of how to get the courses and contacts from pre-clinical schedule info based on a selected request date`
`--(we will get all the courses and the contact info purely based on the semester, not necessarily the exact sessions based on time)`
`--(info from sessions based on time will be included separately - see below)`
`DECLARE @StudentUnivID varchar(10), @ReqStartD datetime`
`SELECT @StudentUnivID='00776659', @ReqStartD='8/14/2017'`

`----- you probably won't be using a table variable like this - I'm just using it for the example of where the data should come from`
`DECLARE @Courses table`
`(`
	`CourseID int,`
	`DepartmentCode varchar(5),`
	`CourseNumber varchar(5),`
	`ShortCourseName varchar(25)`
`)`
`INSERT INTO @Courses`
`(`
	`CourseID,`
	`DepartmentCode,`
	`CourseNumber,`
	`ShortCourseName`
`)`
`SELECT DISTINCT`
	`vc.CourseID,`
	`vc.DepartmentCode,`
	`vc.CourseNumber,`
	`vc.ShortCourseName`
`FROM FCP.dbo.Sessions sess`
`INNER JOIN FCP.dbo.StudentSchedule sch ON sch.SessionID = sess.SessionID`
`INNER JOIN FCP.dbo.StudentSemester ss ON ss.StudentSemesterID = sch.StudentSemesterID`
`INNER JOIN SID.dbo.viewStudent vs ON vs.StudentID=ss.COM_STUDENT_ID`
`INNER JOIN SID.dbo.Semester sem ON sem.SemesterID=sess.SEMESTER_ID`
`INNER JOIN FCP.dbo.Activities a ON a.ActivityID = sess.ActivityID`
`INNER JOIN OSACParticipation.dbo.OPCourse oc ON oc.CourseID = a.CourseID`
`INNER JOIN SID.dbo.viewCourse vc ON (vc.DepartmentCode=oc.DeptCD AND vc.CourseNumber=oc.CourseNo AND vc.IsActive=1)`
`WHERE @ReqStartD BETWEEN sem.StartDate AND sem.EndDate`
`AND vs.UniversityID=@StudentUnivID`

`------ courses`
`SELECT *`
`FROM @Courses c`

`------ contacts`
`SELECT DISTINCT`
	`toc.TimeOffContactID,`
	`toc.UniversityID,`
	`toc.LastName,`
	`toc.FirstName,`
	`toc.Email,`
	`toc.PositionName,`
	`toc.Title,`
	`toc.ActiveCode,`
	`toc.ExcludeFromFollowUpEmails`
`FROM @Courses c`
`INNER JOIN dbo.TimeOffContactCourse tocc ON tocc.CourseID = c.CourseID`
`INNER JOIN dbo.TimeOffContact toc ON toc.TimeOffContactID = tocc.TimeOffContactID`
`*/`





`/*`
`--example of how to find a student's scheduled sessions and facilitators based on a selected request date`
`--(on the page where the student is entering their request - EnterRequests.aspx - you have to log in as a student to see it)`
`--(this info should be included in the new AdditionalInfoXxx columns - see above)`
`DECLARE`
       `@StudentUnivID varchar(10),`
       `@ReqStartD datetime,`
       `@ReqStartT datetime,`
       `@ReqEndD datetime,`
       `@ReqEndT datetime`
`SELECT`
       `@StudentUnivID='00776659',`
       `--@ReqStartD='8/14/2017', @ReqStartT=NULL, @ReqEndD='8/14/2017' --when they haven't selected a time yet (or they select "All Day")`
       `--@ReqStartD='8/14/2017', @ReqStartT='1/1/1900 9:30 AM',@ReqEndD='8/14/2017'  --after they select a specific start time (but no end time yet)`
       `--@ReqStartD='8/14/2017', @ReqStartT='1/1/1900 9:30 AM',@ReqEndD='8/14/2017', @ReqEndT='1/1/1900 10:30 AM'  --end = same day`
       `@ReqStartD='8/14/2017', @ReqStartT='1/1/1900 9:30 AM',@ReqEndD='8/16/2017', @ReqEndT='1/1/1900 10:30 AM'  --end = different day`

`SELECT`
       `vs.StudentID,`
       `vs.UniversityID,`
       `s.SessionDate,`
       `s.StartTime,`
       `s.EndTime,`
       `FCP.dbo.funcGetActivityFullName`
              `(`
                     `a.PrependTitle,`
                     `oc.FCPAppCourseAbbrev,`
                     `at.ActivityTypeName,`
                     `a.ActivityName,`
                     `ct.CourseThreadName`
              `) AS ActivityName,`
       `--`
       `--a Session may have zero, one or multiple Facilitators`
       `--we can display this info to the student on the page when they are submitting their request...`
       `f.LastName, f.FirstName, f.MiddleInit, f.Degree, d.DeptName,`
       `--...but not these columns:`
       `--(this data should be included in the email that goes to the contacts, but not shown to the student)`
       `f.Email, f.SupportName, f.SupportEmail, f.SupportPhone`
`FROM FCP.dbo.StudentSemester ss`
`INNER JOIN SID.dbo.viewStudent vs ON vs.StudentID=ss.COM_STUDENT_ID`
`INNER JOIN FCP.dbo.StudentSchedule sch ON sch.StudentSemesterID = ss.StudentSemesterID`
`INNER JOIN FCP.dbo.Sessions s ON s.SessionID = sch.SessionID`
`INNER JOIN FCP.dbo.Activities a ON a.ActivityID = s.ActivityID`
`INNER JOIN FCP.dbo.ActivityTypes at ON at.ActivityTypeID = a.ActivityTypeID`
`LEFT JOIN OSACParticipation.dbo.OPCourse oc ON oc.CourseID = a.CourseID`
`LEFT JOIN FCP.dbo.CourseThreads ct ON ct.CourseThreadID = a.CourseThreadID`
`LEFT JOIN FCP.dbo.SessionFacilitators sf ON (sf.SessionID = s.SessionID AND sf.DateEnd IS NULL)`
`LEFT JOIN FCP.dbo.Facilitator f ON f.FacilitatorID = sf.FacilitatorID`
`LEFT JOIN FCP.dbo.Departments d ON d.DeptID = f.DeptID`
`WHERE vs.UniversityID=@StudentUnivID`
`AND s.SessionDate IS NOT NULL --exclude "any time during the semester" entries`
`--`
`--to determine if the session dates/times overlap the request dates/times,`
`--assemble each into date+time entries`
`--then look for sess-start <= req-end and sess-end >= req-start`
`AND s.SessionDate + ISNULL(s.StartTime,'1/1/1900') <= ISNULL(@ReqEndD,'1/1/2099') + ISNULL(@ReqEndT,'1/1/1900 11:59 PM')`
`AND s.SessionDate + ISNULL(s.EndTime,'1/1/1900') >= ISNULL(@ReqStartD,'1/1/1900') + ISNULL(@ReqStartT,'1/1/1900')`
`--`
`ORDER BY s.SessionDate, s.StartTime, a.ActivityName`
`*/`



