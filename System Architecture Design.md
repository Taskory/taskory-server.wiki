# System Architecture Design

## KOR

#### 1. 개요

이 문서는 일정 및 할 일 관리 애플리케이션의 시스템 구조 설계를 기술합니다. 본 시스템은 여러 캘린더와 할 일 목록을 효율적으로 관리하기 위해 설계되었으며, 다양한 사용자 요구사항을 충족하기 위한 다층 아키텍처를 기반으로 합니다.

#### 2. 아키텍처 개요

본 시스템은 클라이언트-서버 모델을 따르는 다층 아키텍처로 구성됩니다. 주요 구성 요소는 다음과 같습니다:

1. **프론트엔드 (클라이언트)**
2. **백엔드 (서버)**
3. **데이터베이스**
4. **서드 파티 API**
5. **알림 서비스**

각 구성 요소는 독립적으로 설계되어 있으며, REST API를 통해 통신합니다.

#### 3. 시스템 구성 요소

##### 3.1 프론트엔드

- **기술 스택**: React (TypeScript), HTML, TailwindCSS

- 기능

  :

  - 사용자 인터페이스 제공
  - 캘린더 및 할 일 목록의 시각적 관리
  - 사용자 인증 및 권한 관리
  - REST API를 통한 백엔드와의 통신
  - 푸시 알림 및 실시간 업데이트

##### 3.2 백엔드

- **기술 스택**: Java (Spring Boot)

- 기능

  :

  - 사용자 인증 및 권한 관리
  - 캘린더 및 할 일 목록 관리
  - 데이터베이스와의 통신
  - 서드 파티 API 연동 (구글 캘린더 등)
  - 알림 서비스와의 통신
  - REST API 제공

##### 3.3 데이터베이스

- **기술 스택**: MariaDB

- 기능

  :

  - 사용자 데이터 저장 및 관리
  - 캘린더 및 할 일 목록 데이터 저장
  - 루틴, 태그, 해시태그 데이터 관리
  - 인덱싱 및 쿼리 최적화

##### 3.4 서드 파티 API

- **구성 요소**: Google Calendar API, Facebook API 등

- 기능

  :

  - 소셜 캘린더 연동
  - 외부 서비스와의 인증 및 데이터 동기화

##### 3.5 알림 서비스

- **기술 스택**: Firebase Cloud Messaging (FCM)

- 기능

  :

  - 푸시 알림 전송
  - 이메일 알림 전송
  - 알림 설정 관리

#### 4. 상세 아키텍처

##### 4.1 프론트엔드

프론트엔드는 사용자와 직접 상호작용하는 부분으로, React와 TypeScript를 사용하여 SPA (Single Page Application) 형태로 개발됩니다.

- 구조

  :

  - **Components**: UI를 구성하는 기본 단위
  - **Pages**: 특정 라우트에 대응하는 페이지
  - **Services**: API 호출 및 데이터 관리
  - **State Management**: Redux 또는 Context API를 이용한 전역 상태 관리
  - **Routing**: React Router를 이용한 클라이언트 사이드 라우팅
  - **Styles**: TailwindCSS, DaisyUI를 이용한 스타일링

##### 4.2 백엔드

백엔드는 Spring Boot를 사용하여 개발되며, RESTful API를 제공합니다. 각 기능별로 모듈화된 구조로 설계됩니다.

- 구조

  :

  - **Controller**: HTTP 요청을 처리하고 적절한 서비스 호출
  - **Service**: 비즈니스 로직 처리
  - **Repository**: 데이터베이스와의 상호작용
  - **Entity**: 데이터베이스 테이블과 매핑되는 클래스
  - **DTO**: 데이터 전송 객체
  - **Security**: Spring Security를 이용한 인증 및 권한 관리

##### 4.3 데이터베이스

데이터베이스는 PostgreSQL을 사용하여 관계형 데이터 모델을 기반으로 설계됩니다.

- 테이블 구조

  :

  - **User**: 사용자 정보 (ID, 이름, 이메일, 비밀번호 해시, 소셜 계정 정보 등)
  - **Calendar**: 캘린더 정보 (ID, 사용자 ID, 이름, 설명 등)
  - **Event**: 일정 정보 (ID, 캘린더 ID, 제목, 설명, 시작일, 종료일, 반복 설정 등)
  - **ToDoList**: 할 일 목록 정보 (ID, 사용자 ID, 이름, 설명 등)
  - **Task**: 개별 할 일 정보 (ID, 목록 ID, 제목, 설명, 마감 기한, 우선순위, 완료 여부 등)
  - Check: 할 일에 대한 세부 체크리스트(ID, 제목, 체크 여부, 부모 할 일)
  - **Routine**: 루틴 정보 (ID, 사용자 ID, 이름, 설명, 주기, 알림 설정 등)
  - **Tag**: 태그 정보 (ID, 사용자 ID, 이름 등)
  - **Hashtag**: 해시태그 정보 (ID, 사용자 ID, 이름 등)
  - **Notification**: 알림 정보 (ID, 사용자 ID, 종류, 메시지, 전송 시간 등)

##### 4.4 서드 파티 API 연동

서드 파티 API 연동은 OAuth2를 사용하여 인증을 처리하며, Google Calendar API와 같은 서비스를 통해 데이터 동기화를 수행합니다.

- 구조

  :

  - **OAuth2 Client**: 인증 처리 (Access Token 및 Refresh Token 관리)
  - **API Client**: 서드 파티 API 호출
  - **Sync Service**: 데이터 동기화 로직 (동기화 주기, 변경사항 반영 등)

##### 4.5 알림 서비스

알림 서비스는 FCM을 사용하여 푸시 알림을 전송하며, 이메일 알림은 SMTP 서버를 통해 전송됩니다.

- 구조

  :

  - **Notification Service**: 알림 전송 로직 (푸시 및 이메일)
  - **Push Notification**: FCM을 통한 푸시 알림
  - **Email Notification**: SMTP를 통한 이메일 알림
  - **Notification Settings**: 사용자의 알림 설정 관리

#### 5. 시스템 통신

각 구성 요소는 REST API를 통해 통신하며, 주요 통신 흐름은 다음과 같습니다:

1. 프론트엔드 <-> 백엔드

   :

   - 사용자 인증 (로그인, 회원가입, 비밀번호 재설정 등)
   - 캘린더 및 할 일 목록 CRUD 작업
   - 알림 설정 및 수신

2. 백엔드 <-> 데이터베이스

   :

   - 데이터 저장 및 조회 (사용자, 캘린더, 일정, 할 일 목록 등)

3. 백엔드 <-> 서드 파티 API

   :

   - 소셜 캘린더 동기화 (OAuth2 인증, API 호출 등)

4. 백엔드 <-> 알림 서비스

   :

   - 알림 전송 요청 (푸시 및 이메일)

## ENG

#### 1. Overview

This document outlines the system architecture design for a schedule and task management application. The system is designed to efficiently manage multiple calendars and to-do lists and is based on a multi-layer architecture to meet various user requirements.

#### 2. Architecture Overview

The system follows a multi-layer architecture adhering to a client-server model. The primary components are as follows:

1. **Frontend (Client)**
2. **Backend (Server)**
3. **Database**
4. **Third-Party APIs**
5. **Notification Service**

Each component is designed to operate independently, communicating through REST APIs.

#### 3. System Components

##### 3.1 Frontend

- **Tech Stack**: React (TypeScript), HTML, TailwindCSS
- **Features**:
  - Provide user interface
  - Visual management of calendars and to-do lists
  - User authentication and authorization management
  - Communication with the backend via REST API
  - Push notifications and real-time updates

##### 3.2 Backend

- **Tech Stack**: Java (Spring Boot)
- **Features**:
  - User authentication and authorization management
  - Management of calendars and to-do lists
  - Communication with the database
  - Integration with third-party APIs (e.g., Google Calendar)
  - Communication with notification service
  - Provision of REST APIs

##### 3.3 Database

- **Tech Stack**: MariaDB
- **Features**:
  - Storage and management of user data
  - Storage of calendar and to-do list data
  - Management of routines, tags, and hashtags data
  - Indexing and query optimization

##### 3.4 Third-Party APIs

- **Components**: Google Calendar API, Facebook API, etc.
- **Features**:
  - Integration with social calendars
  - Authentication and data synchronization with external services

##### 3.5 Notification Service

- **Tech Stack**: Firebase Cloud Messaging (FCM)
- **Features**:
  - Sending push notifications
  - Sending email notifications
  - Managing notification settings

#### 4. Detailed Architecture

##### 4.1 Frontend

The frontend interacts directly with users and is developed as a Single Page Application (SPA) using React and TypeScript.

- Structure

  :

  - **Components**: Basic units for UI composition
  - **Pages**: Corresponding pages for specific routes
  - **Services**: API calls and data management
  - **State Management**: Using Redux or Context API for global state management
  - **Routing**: Client-side routing using React Router
  - **Styles**: Styling using CSS-in-JS or SASS

##### 4.2 Backend

The backend is developed using Spring Boot and provides RESTful APIs. It is designed with a modular structure for each functionality.

- Structure

  :

  - **Controller**: Handles HTTP requests and invokes appropriate services
  - **Service**: Handles business logic
  - **Repository**: Manages database interactions
  - **Entity**: Classes mapped to database tables
  - **DTO**: Data Transfer Objects
  - **Security**: Authentication and authorization using Spring Security
  - **Scheduling**: Task scheduling using Quartz or Spring Scheduler

##### 4.3 Database

The database is designed based on a relational data model using PostgreSQL.

- Table Structure

  :

  - **User**: Stores user information (ID, name, email, password hash, social account info, etc.)
  - **Calendar**: Stores calendar information (ID, user ID, name, description, etc.)
  - **Event**: Stores event information (ID, calendar ID, title, description, start date, end date, recurrence settings, etc.)
  - **ToDoList**: Stores to-do list information (ID, user ID, name, description, etc.)
  - **Task**: Stores individual task information (ID, list ID, title, description, due date, priority, completion status, etc.)
  - Check: Checklist for a Task (ID, Title, Checked Status, Parent Task)
  - **Routine**: Stores routine information (ID, user ID, name, description, frequency, notification settings, etc.)
  - **Tag**: Stores tag information (ID, user ID, name, etc.)
  - **Hashtag**: Stores hashtag information (ID, user ID, name, etc.)
  - **Notification**: Stores notification information (ID, user ID, type, message, send time, etc.)

##### 4.4 Third-Party API Integration

Third-party API integration is handled using OAuth2 for authentication, and services like Google Calendar API are used for data synchronization.

- Structure

  :

  - **OAuth2 Client**: Manages authentication (Access Token and Refresh Token management)
  - **API Client**: Handles third-party API calls
  - **Sync Service**: Manages data synchronization logic (synchronization intervals, applying changes, etc.)

##### 4.5 Notification Service

The notification service uses FCM for push notifications and SMTP servers for email notifications.

- Structure

  :

  - **Notification Service**: Logic for sending notifications (push and email)
  - **Push Notification**: Sending push notifications via FCM
  - **Email Notification**: Sending email notifications via SMTP
  - **Notification Settings**: Manages user notification settings

#### 5. System Communication

Each component communicates via REST APIs, and the main communication flows are as follows:

1. **Frontend <-> Backend**:
   - User authentication (login, signup, password reset, etc.)
   - CRUD operations for calendars and to-do lists
   - Notification settings and reception
2. **Backend <-> Database**:
   - Data storage and retrieval (users, calendars, events, to-do lists, etc.)
3. **Backend <-> Third-Party APIs**:
   - Social calendar synchronization (OAuth2 authentication, API calls, etc.)
4. **Backend <-> Notification Service**:
   - Sending notification requests (push and email)