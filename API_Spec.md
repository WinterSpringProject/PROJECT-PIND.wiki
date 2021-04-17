# Models

```
MemberDTO {             // 추후 변경될 부분이 있을듯
  id : Long,            // Member 식별자 id
  email : String,       // Member 이메일
  name : String,        // Member 이름 
  regDate : String($date-time),     // 생성날짜  (삭제될듯?)
  modDate : String($date-time)      // 수정날짜  (삭제될듯?)
}
```

```
ProjectDTO {
  id : Long,                                 // Project 식별자 id(클수록 나중에 생성된 Project)
  title : String,                            // Proiect 제목
  description : String,                       // Project 설명
  content : String,                          // Project 내용
  status : Enum["RECRUIT", "PROCEED", "END"] // 상태정보(RECRUIT:모집중, PROCESS:진행중, END:종료)
  subject : SubjectDTO,                      // 주제 정보
  region : RegionDTO,                        // 지역 정보
  participateNum : Long                      // 참여자 인원수 
  leader : MemberDTO,                        // Project리더 정보
  startDate : String($date-time),            // Project 시작날짜
  maxParticipateNum : Long,                  // 최대 참여가능 인원수
  file : FileDTO                             // Project 이미지파일 정보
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
  id : Long,              // Region 식별자 id (법정동코드)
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

```
FileDTO {
  uploadFile : File,        // 전송할 또는 전송받을 파일(사진)
  uuid : String,            // 파일이 저장될때 파일 이름앞에 붙는 uuid
  path : String,            // 파일이 저장되는 경로
  fileName : String,        // 파일의 이름
  url : String,             // 파일을 요청할때 사용하는 url(path/uuid_filename)
  thumbnailURL : String     // 사진의 경우 썸네일을 요청할때 사용하는 url(path/s_uuid_filename)
}
```

```
ReplyDTO {
  id : Long,                     // Reply 식별자 id(클수록 나중에 생성된 Reply)     
  project_id : Long,             // Reply가 등록된 Project의 id
  member_id : Long,              // Reply를 등록한 Member의 id
  member_name : String,          // Reply를 등록한 Member의 name
  content : String,              // Reply 내용 
  regDate : String($date-time),  // Reply 등록한 날짜
  modDate : String($date-time)   // Reply 수정한 날짜
}
```



# Project

| Description | Method | URL                   | Request                                                      | Response                    |
| ----------- | ------ | --------------------- | ------------------------------------------------------------ | --------------------------- |
| 전체 조회   | GET    | /project/list         | page : 조회할 페이지번호(default:1)<br />size : 페이지당 조회 데이터 수(default:10)<br />type: 검색조건(title-content-leader)<br />keyword : 검색할 키워드 | PageResultDTO\<ProjectDTO\> |
| 조회        | GET    | /project/{project_id} | X                                                            | ProjectDTO                  |
| 등록        | POST   | /project              | form-data에 담아서 전송!<br />project : ProjectDTO<br />file : 이미지파일 | {projectTitle : String}     |
| 수정        | PUT    | /project              | ProjectDTO                                                   | {projectTitle : String}     |
| 삭제        | DELETE | /project/{project_id} | X                                                            | {projectTitle : String}     |

<details>
<summary> <b> 전체 조회 Request Sample </b>  </summary>

```
- 검색조건을 주지 않고, 페이지당 10개의 프로젝트를 조회할때, 1번째 페이지 요청 
>> /project/list

- 검색조건을 주지 않고, 페이지당 5개의 프로젝트를 조회할때, 3번째 페이지 요청
>> /project/list?size=5&page=3

- 검색조건(제목에 'apple' 포함)을 주고, 페이지당 10개의 프로젝트를 조회할때, 1번째 페이지 요청
>> /project/list?type=title&keyword=apple

- 검색조건(제목,내용,리더에 'apple' 포함)을 주고, 페이지당 5개의 프로젝트를 조회할때, 3번째 페이지 요청
>> /project/list?size=5&page=3&type=title-content-leader&keyword=apple
```

<br>
</details>

<details>
<summary> <b> 전체 조회 Response Sample </b>  </summary>

```
{
  "dtoList": [
    {
      "id": 50,
      "title": "50번째 project!!",
      "description": "50번째 project 입니다.~~~",
      "content": "Lorem Ipsum .... ",
      "status": "END",
      "subject": {
        "id": 1,
        "subject1": "프로그래밍",
        "subject2": "자바"
      },
      "region": {
        "id": 1144012000,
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
      },
      "startDate": "2021-05-09T20:54:50.823579",
      "maxParticipateNum": 100,
      "file": {                   // project이미지가 없으면 null 있으면 값이 담겨있다. 
        "uploadFile": null,
        "uuid": "9fb1eee7-50ec-4995-8056-3357044169b1",
        "path": "2021/4/10",
        "fileName": "프로로젝트이미지.jpg",
        "url": "2021/4/10/9fb1eee7-50ec-4995-8056-3357044169b1_프로젝트이미지.jpg",
        "thumbnailURL": "2021/4/10/s_9fb1eee7-50ec-4995-8056-3357044169b1_프로젝트이미지.jpg",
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
  "next": false,
  "pageList": [1, 2, 3, 4, 5]
}
```

<br>
</details>

<details>
<summary> <b> 조회 Response Sample </b>  </summary>

```
{
    "id": 50,
    "title": "50번째 project!!",
    "description": "50번째 project 입니다.~~~",
    "content": "Lorem Ipsum .... ",
    "status": "END",
    "subject": {
       "id": 1,
       "subject1": "프로그래밍",
       "subject2": "자바"
   },
   "region": {
       "id": 1144012000,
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
   },
   "startDate": "2021-05-09T20:54:50.823579",
   "maxParticipateNum": 100,
   "file": {                   // project이미지가 없으면 null 있으면 값이 담겨있다. 
      "uploadFile": null,
      "uuid": "9fb1eee7-50ec-4995-8056-3357044169b1",
      "path": "2021/4/10",
      "fileName": "프로로젝트이미지.jpg",
      "url": "2021/4/10/9fb1eee7-50ec-4995-8056-3357044169b1_프로젝트이미지.jpg",
      "thumbnailURL": "2021/4/10/s_9fb1eee7-50ec-4995-8056-3357044169b1_프로젝트이미지.jpg",
    }
}
```

<br>
</details>

<details>
<summary> <b> 등록 Request Sample </b>  </summary>

```
form-data에 담아서 전송!! (file : 프로젝트이미지파일, project : ProjectDTO)

ProjectDTO 아래와 같이 구성
         ↓↓↓ 
{
  "title": "project title",
  "description": "project description",
  "content" : "project content ~~~~~~~",
  "leader": {
    "id": 2
  },
  "region": {
    "id": 1144012000
  },
  "subject": {
    "id": 2
  },
  "maxParticipateNum": 20,
  "startDate": "2021-04-10T08:02:50.177Z"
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
  "content" : "project content ~~~~~~~",
  "region": {
    "id": 1168010300
  },
  "subject": {
    "id": 4
  },
  "status": "END",
  "maxParticipateNum": 20,
  "startDate": "2021-04-10T08:02:50.177Z"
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



# Region

| Description      | Method | URL                                                       | Request                                                | Response          |
| ---------------- | ------ | --------------------------------------------------------- | ------------------------------------------------------ | ----------------- |
| region 조회      | GET    | /region/{region_id}<br />** region_id는 법정동코드입니다. |                                                        | RegionDTO         |
| region 목록 조회 | GET    | /region                                                   | region1 : 지역대분류(시)<br />region2 : 지역중분류(구) | List\<RegionDTO\> |



<details>
<summary> <b> region 목록 조회 Request Sample </b>  </summary>

```
- 대분류(시) 목록을 조회 
>> /region

- 중분류(구) 목록을 조회   
>> /region?region1=서울특별시      // 서울특별시에 속해있는 지역 목록을 조회한다.

- 소분류(동) 목록을 조회
>> /region?region1=서울특별시&region2=강남구   // 서울특별시 강남구에 속해있는 지역 목록을 조회한다. 
```

<br>
</details>



# Subject

| Description       | Method | URL                   | Request               | Response           |
| ----------------- | ------ | --------------------- | --------------------- | ------------------ |
| subject 조회      | GET    | /subject/{subject_id} |                       | SubjectDTO         |
| subject 목록 조회 | GET    | /subject              | subject1 : 주제대분류 | List\<SubjectDTO\> |

<details>
<summary> <b> subject 목록 조회 Request Sample </b>  </summary>


```
- 대분류 목록을 조회 
>> /subject

- 소분류 목록을 조회   
>> /subject?subject1=프로그래밍      // 프로그래밍에 속해있는 소분류 목록을 조회한다. 
```

<br>
</details>



# Participate (x)

| Description | Method | URL                           | Request        | Response                                             |
| ----------- | ------ | ----------------------------- | -------------- | ---------------------------------------------------- |
| 조회        | GET    | /participate/{project_id}     |                | List<{MemberDTO,<br />role : int}>                   |
| 등록        | POST   | /participate                  | ParticipateDTO | {member_name : String,<br /> project_title : String} |
| 수정        | PUT    | /participate                  | ParticipateDTO | {member_name : String,<br />role : int}              |
| 삭제        | DELETE | /participate/{participate_id} |                | {member_name :String,<br />project_title :String}    |


