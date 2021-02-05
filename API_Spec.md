# Project

| Description    | Method | URL                   | Body Request | Response                       |
| -------------- | ------ | --------------------- | ------------ | ------------------------------ |
| 전체 목록 조회 | GET    | /project/list         |              | project/list.html              |
| 조회           | GET    | /project/{project_id} |              | project/detail.html            |
| 등록화면       | GET    | /project/register     |              | project/register.html          |
| 등록           | POST   | /project/register     | ProjectDTO   | redirect: /project/list        |
| 수정/삭제 화면 | GET    | /project/modify       |              | project/modify.html            |
| 수정           | PUT    | /project/{project_id} | ProjectDTO   | redirect:/project/{project_id} |
| 삭제           | DELETE | /project/{project_id} |              | redirect:/project/list         |



# Member

| Description    | Method | URL                 | Body Request | Response                     |
| -------------- | ------ | ------------------- | ------------ | ---------------------------- |
| 조회           | GET    | /member/{member_id} |              | member/detail.html           |
| 등록화면       | GET    | /member/register    |              | member/register.html         |
| 등록           | POST   | /member/register    | MemberDTO    | redirect:/                   |
| 수정/삭제 화면 | GET    | /member/modify      |              | member/modify.html           |
| 수정           | PUT    | /member/{member_id} | MemberDTO    | redirect:/member/{member_id} |
| 삭제           | DELETE | /member/{member_id} |              | redirect:/                   |



# Participate

| Description           | Method | URL                           | Body Request            | Response                     |
| --------------------- | ------ | ----------------------------- | ----------------------- | ---------------------------- |
| project 중심 목록조회 | GET    | /participate/{project_id}     |                         | {Member 정보, role}          |
| 등록                  | POST   | /participate/register         | {member_id, project_id} | {member_name, project_title} |
| 수정                  | PUT    | /participate/{participate_id} |                         | {member_name, role}          |
| 삭제                  | DELETE | /participate/{participate_id} |                         | {member_name, project_title} |



# Region & Subject

| Description  | Method | URL                    | Body Request | Response   |
| ------------ | ------ | ---------------------- | ------------ | ---------- |
| region 조회  | GET    | /region/{region번호}   |              | RegionDTO  |
| subject 조회 | GET    | /subject/{subject번호} |              | SubjectDTO |