# Project

| Description | Method | URL                   | Request    | Response                |
| ----------- | ------ | --------------------- | ---------- | ----------------------- |
| 전체 조회   | GET    | /project/all          |            | List\<ProjectDTO\>      |
| 조회        | GET    | /project/{project_id} |            | ProjectDTO              |
| 등록        | POST   | /project              | ProjectDTO | {projectTitle : String} |
| 수정        | PUT    | /project              | ProjectDTO | {projectTitle : String} |
| 삭제        | DELETE | /project/{project_id} |            | {projectTitle : String} |



# Member

| Description | Method | URL                 | Request   | Response              |
| ----------- | ------ | ------------------- | --------- | --------------------- |
| 조회        | GET    | /member/{member_id} |           | MemberDTO             |
| 등록        | POST   | /member             | MemberDTO | {memberName : String} |
| 수정        | PUT    | /member             | MemberDTO | {memberName : String} |
| 삭제        | DELETE | /member/{member_id} |           | {memberName : String} |



# Participate

| Description | Method | URL                           | Request        | Response                                             |
| ----------- | ------ | ----------------------------- | -------------- | ---------------------------------------------------- |
| 조회        | GET    | /participate/{project_id}     |                | List<{MemberDTO,<br />role : int}>                   |
| 등록        | POST   | /participate                  | ParticipateDTO | {member_name : String,<br /> project_title : String} |
| 수정        | PUT    | /participate                  | ParticipateDTO | {member_name : String,<br />role : int}              |
| 삭제        | DELETE | /participate/{participate_id} |                | {member_name :String,<br />project_title :String}    |



# Region & Subject

| Description  | Method | URL                    | Request | Response   |
| ------------ | ------ | ---------------------- | ------- | ---------- |
| region 조회  | GET    | /region/{region번호}   |         | RegionDTO  |
| subject 조회 | GET    | /subject/{subject번호} |         | SubjectDTO |