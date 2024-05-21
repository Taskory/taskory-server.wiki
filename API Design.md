### 개요

본 API 설계서는 여러 캘린더를 필요로 하거나 캘린더와 할 일 그룹을 병행하여 사용해야 하는 사용자가 효율적으로 일정을 관리할 수 있도록 돕기 위해 개발된 서비스의 API 명세서를 제공합니다.

### 1. 사용자 관리

#### 1.1 사용자 등록

- **URL**: `/api/users/register`

- **Method**: `POST`

- Request Body

  :

  ```
  
  
  {
    "name": "string",
    "email": "string",
    "password": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "id": "string",
    "name": "string",
    "email": "string"
  }
  ```

#### 1.2 사용자 로그인

- **URL**: `/api/users/login`

- **Method**: `POST`

- Request Body

  :

  ```
  
  
  {
    "email": "string",
    "password": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "token": "string"
  }
  ```

#### 1.3 사용자 프로필 조회 및 수정

- **URL**: `/api/users/profile`

- **Method**: `GET`, `PUT`

- Request Body (PUT)

  :

  ```
  
  
  {
    "name": "string",
    "email": "string",
    "password": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "id": "string",
    "name": "string",
    "email": "string"
  }
  ```

#### 1.4 소셜 로그인

- **URL**: `/api/users/social-login`

- **Method**: `POST`

- Request Body

  :

  ```
  
  
  {
    "provider": "string",
    "token": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "token": "string"
  }
  ```

### 2. 캘린더 관리

#### 2.1 이벤트 생성

- **URL**: `/api/events`

- **Method**: `POST`

- Request Body

  :

  ```
  
  
  {
    "title": "string",
    "tag": ["string"]
    "hashtag": ["string"]
    "description": "string",
    "startDate": "string",
    "endDate": "string",
    "location": "string"
  }
  ```

- Response

  :

  ```
  
  
  { 
    "id": "string"
    "title": "string",
    "tag": ["string"]
    "hashtag": ["string"]
    "description": "string",
    "startDate": "string",
    "endDate": "string",
    "location": "string"
  }
  ```

#### 2.2 이벤트 조회

- **URL**: `/api/events`

- **Method**: `GET`

- Response

  :

  ```
  
  
  [
    {
    "id": "string"
    "title": "string",
    "tag": ["string"]
    "hashtag": ["string"]
    "description": "string",
    "startDate": "string",
    "endDate": "string",
    "location": "string"
    }
  ]
  ```

#### 2.3 이벤트 수정

- **URL**: `/api/events/{eventId}`

- **Method**: `PUT`

- Request Body

  :

  ```
  
  
  {
    "title": "string",
    "tag": ["string"]
    "hashtag": ["string"]
    "description": "string",
    "startDate": "string",
    "endDate": "string",
    "location": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "id": "string"
    "title": "string",
    "tag": ["string"]
    "hashtag": ["string"]
    "description": "string",
    "startDate": "string",
    "endDate": "string",
    "location": "string"
  }
  ```

#### 2.4 이벤트 삭제

- **URL**: `/api/events/{eventId}`

- **Method**: `DELETE`

- Response

  :

  ```
  
  
  {
    "message": "Event deleted successfully."
  }
  ```

### 3. 할 일 그룹 관리

#### 3.1 할 일 그룹 생성

- **URL**: `/api/task-groups`

- **Method**: `POST`

- Request Body

  :

  ```
  
  
  {
    "title": "string",
    "hashtag": ["string"]
    "description": "string"
    "schedulesId": "String"
  }
  ```

- Response

  :

  ```
  
  
  {
    "id": "string",
    "title": "string",
    "hashtag": ["string"]
    "description": "string"
    "schedulesId": "String"
  }
  ```

#### 3.2 할 일 그룹 조회

- **URL**: `/api/task-groups`

- **Method**: `GET`

- Response

  :

  ```
  
  
  [
    {
      "id": "string",
      "title": "string",
      "hashtag": ["string"]
      "description": "string"
      "schedulesId": "String"
    }
  ]
  ```

#### 3.3 할 일 그룹 수정

- **URL**: `/api/task-groups/{groupsId}`

- **Method**: `PUT`

- Request Body

  :

  ```
  
  
  {
    "title": "string",
    "hashtag": ["string"]
    "description": "string"
    "schedulesId": "String"
  }
  ```

- Response

  :

  ```
  
  
  {
    "title": "string",
    "hashtag": ["string"]
    "description": "string"
    "schedulesId": "String"
  }
  ```

#### 3.4 할 일 그룹 삭제

- **URL**: `/api/task-groups/{groupsId}`

- **Method**: `DELETE`

- Response

  :

  ```
  
  
  {
    "message": "Task group deleted successfully."
  }
  ```

#### 3.5 할 일 생성

- **URL**: `/api/tasks`

- **Method**: `POST`

- Request Body

  :

  ```
  
  
  {
    "title": "string",
    "groupsId": "string",
    "tag": ["string"]
    "hashtag": ["string"]
    "description": "string",
    "dueDate": "string",
    "status": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "id": "string",
    "title": "string",
    "groupsId": "string",
    "tag": ["string"]
    "hashtag": ["string"]
    "description": "string",
    "dueDate": "string",
    "status": "string"
  }
  ```

#### 3.6 할 일 조회

- **URL**: `/api/tasks`

- **Method**: `GET`

- Response

  :

  ```
  
  
  [
    {
      "id": "string",
      "title": "string",
      "groupsId": "string",
      "tag": ["string"]
      "hashtag": ["string"]
      "description": "string",
      "dueDate": "string",
      "status": "string"
    }
  ]
  ```

#### 3.7 할 일 수정

- **URL**: `/api/tasks/{taskId}`

- **Method**: `PUT`

- Request Body

  :

  ```
  
  
  {
    "title": "string",
    "groupsId": "string",
    "tag": ["string"]
    "hashtag": ["string"]
    "description": "string",
    "dueDate": "string",
    "status": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "id": "string",
    "title": "string",
    "groupsId": "string",
    "tag": ["string"]
    "hashtag": ["string"]
    "description": "string",
    "dueDate": "string",
    "status": "string"
  }
  ```

#### 3.8 할 일 삭제

- **URL**: `/api/tasks/{taskId}`

- **Method**: `DELETE`

- Response

  :

  ```
  
  
  {
    "message": "Todo deleted successfully."
  }
  ```

### 4. 체크리스트 관리

#### 4.1 체크리스트 항목 생성

- **URL**: `/api/checklists`

- **Method**: `POST`

- Request Body

  :

  ```
  
  
  {
    "taskId": "string",
    "title": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "id": "string",
    "taskId": "string",
    "title": "string",
    "completed": "boolean"
  }
  ```

#### 4.2 체크리스트 항목 수정

- **URL**: `/api/checklists/{checkitemId}`

- **Method**: `PUT`

- Request Body

  :

  ```
  
  
  {
    "title": "string",
    "completed": "boolean"
  }
  ```

- Response

  :

  ```
  
  
  {
    "id": "string",
    "taskId": "string",
    "title": "string",
    "completed": "boolean"
  }
  ```

#### 4.3 체크리스트 항목 삭제

- **URL**: `/api/checklists/{checkitemId}`

- **Method**: `DELETE`

- Response

  :

  ```
  
  
  {
    "message": "Checklist item deleted successfully."
  }
  ```

### 5. 루틴 관리

#### 5.1 루틴 생성

- **URL**: `/api/routines`

- **Method**: `POST`

- Request Body

  :

  ```
  
  
  {
    "title": "string",
    "description": "string",
    "daysOfWeek": ["string"]
  }
  ```
  
- Response

  :

  ```
  
  
  {
    "id": "string",
    "title": "string",
    "description": "string",
    "daysOfWeek": ["string"]
  }
  ```

#### 5.2 루틴 조회

- **URL**: `/api/routines`

- **Method**: `GET`

- Response

  :

  ```
  
  
  [
    {
      "id": "string",
      "title": "string",
      "description": "string",
      "daysOfWeek": ["string"]
    }
  ]
  ```

#### 5.3 루틴 수정

- **URL**: `/api/routines/{routineId}`

- **Method**: `PUT`

- Request Body

  :

  ```
  
  
  {
    "title": "string",
    "description": "string",
    "daysOfWeek": ["string"]
  }
  ```
  
- Response

  :

  ```
  
  
  {
    "id": "string",
    "title": "string",
    "description": "string",
    "daysOfWeek": ["string"]
  }
  ```

#### 5.4 루틴 삭제

- **URL**: `/api/routines/{routineId}`

- **Method**: `DELETE`

- Response

  :

  ```
  
  
  {
    "message": "Routine deleted successfully."
  }
  ```

#### 5.5 루틴 실행 기록

- **URL**: `/api/routines/{routineId}/logs`

- **Method**: `POST`

- Request Body

  :

  ```
  
  
  {
    "status": "string",
    "timestamp": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "id": "string",
    "routineId": "string",
    "status": "string",
    "timestamp": "string"
  }
  ```

#### 5.6 루틴 실행 로그 조회

- **URL**: `/api/routines/{routineId}/logs`

- **Method**: `GET`

- Response

  :

  ```
  
  
  [
    {
      "id": "string",
      "routineId": "string",
      "status": "string",
      "timestamp": "string"
    }
  ]
  ```

### 6. 태그 관리

#### 6.1 태그 생성

- **URL**: `/api/tags`

- **Method**: `POST`

- Request Body

  :

  ```
  
  
  {
    "name": "string"
    "color": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "id": "string",
    "name": "string"
    "color": "string"
  }
  ```

#### 6.2 태그 조회

- **URL**: `/api/tags`

- **Method**: `GET`

- Response

  :

  ```
  
  
  [
    {
      "id": "string",
      "name": "string",
      "color": "string"
    }
  ]
  ```

#### 6.3 태그 수정

- **URL**: `/api/tags/{tagId}`

- **Method**: `PUT`

- Request Body

  :

  ```
  
  
  {
    "name": "string"
    "color": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "id": "string",
    "name": "string"
    "color": "string"
  }
  ```

#### 6.4 태그 삭제

- **URL**: `/api/tags/{tagId}`

- **Method**: `DELETE`

- Response

  :

  ```
  
  
  {
    "message": "Tag deleted successfully."
  }
  ```

### 7. 통계 및 리포트 기능

#### 7.1 일정 보고서 생성

- **URL**: `/api/reports/schedules`

- **Method**: `POST`

- Request Body

  :

  ```
  
  
  {
    "startDate": "string",
    "endDate": "string",
    "criteria": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "reportId": "string",
    "status": "string"
  }
  ```

#### 7.2 일정 보고서 조회

- **URL**: `/api/reports/schedules/{reportId}`

- **Method**: `GET`

- Response

  :

  ```
  
  
  {
    "reportId": "string",
    "data": {}
  }
  ```

#### 7.3 작업 보고서 생성

- **URL**: `/api/reports/tasks`

- **Method**: `POST`

- Request Body

  :

  ```
  
  
  {
    "startDate": "string",
    "endDate": "string",
    "criteria": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "reportId": "string",
    "status": "string"
  }
  ```

#### 7.4 작업 보고서 조회

- **URL**: `/api/reports/tasks/{reportId}`

- **Method**: `GET`

- Response

  :

  ```
  
  
  {
    "reportId": "string",
    "data": {}
  }
  ```

#### 7.5 루틴 보고서 생성

- **URL**: `/api/reports/routines`

- **Method**: `POST`

- Request Body

  :

  ```
  
  
  {
    "startDate": "string",
    "endDate": "string",
    "criteria": "string"
  }
  ```

- Response

  :

  ```
  
  
  {
    "reportId": "string",
    "status": "string"
  }
  ```

#### 7.6 루틴 보고서 조회

- **URL**: `/api/reports/routines/{reportId}`

- **Method**: `GET`

- Response

  :

  ```
  
  
  {
    "reportId": "string",
    "data": {}
  }
  ```
