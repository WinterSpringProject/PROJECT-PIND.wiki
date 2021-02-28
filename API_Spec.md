# Models

```
MemberDTO {             // 추후 변경될 부분이 있을듯
  id : Long,            // Member 식별자 id
  email : String,       // Member 이메일
  name : String,        // Member 이름 
  regDate : String,     // 생성날짜  (삭제될듯?)
  modDate : String      // 수정날짜  (삭제될듯?)
}
```

```
ProjectDTO {
  id : Long,                                 // Project 식별자 id(클수록 나중에 생성된 Project)
  title : String,                            // Proiect 제목
  descripton : String,                       // Project 상세설명 
  subject : SubjectDTO,                      // 주제 정보
  region : RegionDTO,                        // 지역 정보 
  status : Enum["RECRUIT", "PROCEED", "END"] // 상태정보(RECRUIT:모집중, PROCESS:진행중, END:종료)
  leader : MemberDTO,                        // Project리더 정보
  participateNum : Long                      // 참여자 인원수 
}
```

```
SubjectDTO {
  id : Long,             // Subject 식별자 id
  subject1 : String,     // 대분류
  subject2 : String      // 소분류
}
```

```
RegionDTO {
  id : Long,              // Region 식별자 id
  region1 : String,       // 시 
  region2 : String,       // 구
  region3 : String        // 동
}
```

```
PageResultDTO {
  dtoList : 임의의 DTO배열,     // 페이지처리 대상이 되는 dto배열, ex) [ProjectDTO, ProjectDTO, ...]
  totalPage : Integer,       // 총 페이지 수 
  page : Integer,            // 현재 페이지 번호
  size : Integer,            // 한 페이지에 표시하는 대상의 개수
  startPage : Integer,       // 페이지바에 표시되는 첫번째 페이지 번호 
  endPage : Integer,         // 페이지바에 표지되는 마지막 페이지 번호
  prev : boolean,            // 페이지바에 이전(prev)표지 여부
  next : boolean,            // 페이지바에 다음(next)표시 여부
  pageList : Integer 배열     // 페이지바에 나와야 하는 숫자
                             // ex) 11~16페이지 번호가 페이지바에 나와야할 경우 [11, 12, 13, 14, 15, 16]
}
```



# Project

| Description | Method | URL                   | Request                                                      | Response                    |
| ----------- | ------ | --------------------- | ------------------------------------------------------------ | --------------------------- |
| 전체 조회   | GET    | /project/list         | page : 조회할 페이지번호(default:1)<br />size : 페이지당 조회 데이터 수(default:10) | PageResultDTO\<ProjectDTO\> |
| 조회        | GET    | /project/{project_id} | X                                                            | ProjectDTO                  |
| 등록        | POST   | /project              | ProjectDTO                                                   | {projectTitle : String}     |
| 수정        | PUT    | /project              | ProjectDTO                                                   | {projectTitle : String}     |
| 삭제        | DELETE | /project/{project_id} | X                                                            | {projectTitle : String}     |

<details>
<summary> <b> 전체 조회 Response Sample </b>  </summary>

```
{
  "dtoList": [
    {
      "id": 50,
      "title": "50번째 project!!",
      "description": "50번째 project 입니다.~~~",
      "status": "END",
      "subject": {
        "id": 1,
        "subject1": "프로그래밍",
        "subject2": "자바"
      },
      "region": {
        "id": 1,
        "region1": "서울시",
        "region2": "마포구",
        "region3": "서교동"
      },
      "participateNum": 50,
      "leader": {
        "id": 50,
        "email": null,            // 항상 null 담겨있음.
        "name": "member50",
        "regDate": null,          // 항상 null 담겨있음.
        "modDate": null           // 항상 null 담겨있음.
      }
    },
    
   ... 생략 ... 
  ],
  "totalPage": 5,
  "page": 1,
  "size": 10,
  "startPage": 1,
  "endPage": 5,
  "prev": false,
  "next": true,
  "pageList": [1, 2, 3, 4, 5]
}
```

<br>
</details>

<details>
<summary> <b> 조회 Response Sample </b>  </summary>

```
{
  "id": 1,
  "title": "1번째 project!!",
  "description": "1번째 project 입니다.~~~",
  "status": "PROCEED",
  "subject": {
    "id": 1,
    "subject1": "프로그래밍",
    "subject2": "자바"
  },
  "region": {
    "id": 1,
    "region1": "서울시",
    "region2": "마포구",
    "region3": "서교동"
  },
  "participateNum": 50,
  "leader": {
    "id": 1,
    "email": null,            // 항상 null 담겨있음.
    "name": "member1",
    "regDate": null,          // 항상 null 담겨있음.
    "modDate": null          // 항상 null 담겨있음.
  }
}
```


<br>
</details>

<details>
<summary> <b> 등록 Request Sample </b>  </summary>

```
{
  "title": "project title"
  "description": "project description",
  "leader": {
    "id": 2
  },
  "region": {
    "id": 1
  },
  "subject": {
    "id": 2
  }
}
```
<br>
</details>

<details>
<summary> <b> 수정 Request Sample </b>  </summary>

```
{
  "id": 1,               // 수정 대상 반드시 지정해야함.
  "title": "수정 title",
  "description": "수정 description",
  "region": {
    "id": 3
  },
  "subject": {
    "id": 4
  },
  "status": "END"
}
```
<br>
</details>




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



