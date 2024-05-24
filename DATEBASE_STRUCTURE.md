1. **Event  **:
   - id: 일정의 고유 식별자
   - parent_user: 일정을 생성한 사용자의 식별자
   - title: 일정의 이름
   - tag: 일정에 대한 태그 또는 카테고리 - nullable
   - hashtag: 일정의 해시태그 - nullable
   - description: 일정에 대한 추가 설명 또는 메모 - nullable
   - start_date_time: 일정 시작 일시
   - end_date_time: 일정 종료 일시
   - location: 일정이 진행되는 장소 - nullable
   - child_task_group: 해당 일정과 연관된 작업 집합의 식별자 - nullable
2. **Task Group  **:
   - id: 작업 집합의 고유 식별자
   - parent_user: 작업 집합을 생성한 사용자의 식별자
   - title: 작업 집합의 이름
   - hashtag: 작업 집합의 해시태그 - nullable
   - description: 작업 집합에 대한 추가 설명 또는 메모 - nullable
   - parent_schedule: 해당 작업 집합과 연관된 일정의 식별자 - nullable
   - child_tasks: 해당 작업 집합의 작업들 - nullable
3. **Task  **:
   - id: 작업의 고유 식별자
   - parent_user: 작업을 생성한 사용자의 식별자
   - title: 작업의 이름
   - parent_task_group: 해당 작업과 연관된 작업 집합의 식별자 - nullable
   - tag: 작업에 대한 태그 또는 카테고리 - nullable
   - hashtag: 작업의 해시태그 - nullable
   - description: 작업에 대한 추가 설명 또는 메모 - nullable
   - status: 작업의 상태 (Todo, InProgress, Done 등)
   - due_date_time: 작업의 마감 일시
4. **Checklist  **
   1. id: 체크의 고유 식별자
   2. parent_user: 체크를 생성한 사용자의 식별자
   3. title: 체크의 이름
   4. parent_task: 해당 체크와 연관된 작업의 식별자
   5. completed - boolean: 체크 여부
5. **Routine  **:
   - id: 루틴의 고유 식별자
   - parent_user: 루틴을 생성한 사용자의 식별자
   - title: 루틴의 이름
   - description: 루틴에 대한 추가 설명 또는 메모 - nullable
   - days: 루틴이 발생하는 요일 또는 주기
6. **Tag  **:
   - id: 태그의 고유 식별자
   - parent_user: 태그를 생성한 사용자의 식별자
   - name: 태그의 이름
   - color: 태그의 색상
7. **Hashtag  **:
   - id: 해시태그의 고유 식별자
   - parent_user: 해시태그를 생성한 사용자의 식별자
   - name: 해시태그의 이름
8. User  

   - id: 사용자의 고유 식별자

   - username: 사용자의 id or email

   - social_account: 사용자가 연동한 소셜 계정 정보
   
   - password
9. SocialAccount
   - id: 소셜 연동 계정의 고유 식별자
   - subid: 소셜 연동에서 제공하는 고유 id
   - user_id: 사용자의 고유 id
   - username: 소셜 계정의 이메일 및 ID
   - name: 소셜 계정에서의 사용자의 이름
   - provider: 소셜 제공자(ex. google, facebook)
