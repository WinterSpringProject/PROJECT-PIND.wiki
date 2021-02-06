# Project

| Description | Method | URL                   | Request    | Response             |
| ----------- | ------ | --------------------- | ---------- | -------------------- |
| 전체 조회   | GET    | /project/all          |            | List\<ProjectDTO\>   |
| 조회        | GET    | /project/{project_id} |            | ProjectDTO           |
| 등록        | POST   | /project              | ProjectDTO | String: projectTitle |
| 수정        | PUT    | /project              | ProjectDTO | String: projectTitle |
| 삭제        | DELETE | /project/{project_id} |            | String: projectTitle |



# Member

| Description | Method | URL                 | Request   | Response           |
| ----------- | ------ | ------------------- | --------- | ------------------ |
| 조회        | GET    | /member/{member_id} |           | MemberDTO          |
| 등록        | POST   | /member             | MemberDTO | String: memberName |
| 수정        | PUT    | /member             | MemberDTO | String: memberName |
| 삭제        | DELETE | /member/{member_id} |           | String: memberName |

# Participate

| Description | Method | URL                           | Request        | Response                     |
| ----------- | ------ | ----------------------------- | -------------- | ---------------------------- |
| 조회        | GET    | /participate/{project_id}     |                | {MemberDTO, role}            |
| 등록        | POST   | /participate                  | ParticipateDTO | {member_name, project_title} |
| 수정        | PUT    | /participate                  | ParticipateDTO | {member_name, role}          |
| 삭제        | DELETE | /participate/{participate_id} |                | {member_name, project_title} |



# Region & Subject

| Description  | Method | URL                    | Request | Response   |
| ------------ | ------ | ---------------------- | ------- | ---------- |
| region 조회  | GET    | /region/{region번호}   |         | RegionDTO  |
| subject 조회 | GET    | /subject/{subject번호} |         | SubjectDTO |