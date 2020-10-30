|Page|Old|New|
|---|---|---|
|Demos main|/demos/|/productions/demos --> /demos/|
|Demo detail|/demos/realdetail.php?id=1|/productions/{id}/{name} --> /demos/{id}/{name}|
|Download|/demos/download.php?id=1| thru LegacyDownload|
|List by group|/demos/list.php?group=6&source=group|/groups/{id}/{name}|
|List by starting letter|/demos/list.php?demoname=J&source=demoname|/productions/demos/namestart/{letter}|
|List by starting letter group|/demos/list.php?groupname=N&source=groupname|/productions/demos/groupstart/{letter}|
|List by year|/demos/list.php?year=2020&source=year|/year/{year}|
|List by search|/demos/list.php?search=search&source=search|/search/?search={search}|
|Latest Demos|/demos/list.php?source=latest|/productions/demos/latestadded|
|Top Downloaded|/demos/list.php?source=topdownloaded|/productions/demos/topdownloaded|
|Top Voted|/demos/list.php?source=toprated|/productions/demos/toprated|


*) Lists Paginated= &page=1&pagesize=10

|Page|Old|New|
|---|---|---|
|Tools and Emus|/tools/|   |
|Programming|/programming/index.php   | /programming  | 
|Guestbook|/guestbook/   |/guestbook   |
|Links|/links/   | /links  |
|Parties|/demos/parties.php|/parties|
|Contact|/contact||
|About|/about/|/help/about|
|Register|/register/|/account/register|
|Forgot Password|/register/lostpw.php|/account/forgotpassword|
|Control Center|/user/default.php|/account|
|Edit Profile|/user/profile.php|/account/publicprofile|
|Personal Top Demo List|/user/personal.php|/favorites/{userId}|
|Change Password|/user/changepw.php|/account/password|
|Change Email|/user/changeemail.php|/account|