**주제**: 채팅방 초대 기능 중심으로 2주차 개발 범위 설정

---

## 주요 논의 사항

### 1. 기능 흐름
- 회원가입 → 로그인 → 채팅방 생성 → 초대 → 초대 받은 사람 가입 및 수락

### 2. 보안 방향
- 보안은 최소화하되, **비밀번호 해싱은 필수 적용** (예: BCrypt)

### 3. 채팅방 초대 방식
- `roomId`는 고유한 문자열로 설정
- 초대 API: `/api/rooms/{roomId}/invite`
- 초대받은 사용자는 `/api/invitations`에서 초대 목록 확인 가능
- 수락 시: `/api/invitations/{inviteId}/accept` 호출

### 4. DB 테이블 정리

#### Users
- `id`, `email`, `password(해싱된 값)`, `name`, `created_at`, `updated_at`

#### ChatRooms
- `id`, `name`, `created_at`, `updated_at`

#### RoomMembers
- `id`, `user_id`, `chatroom_id`, `role(방장/일반/봇)`, `joined_at`

#### Invitations
- `id`, `chatroom_id`, `inviter_id`, `invitee_id`, `status(pending, accepted, rejected)`, `invited_at`, `responded_at`

### 5. API 설계 정리

```
회원가입                POST /api/auth/signup
로그인                  POST /api/auth/login
로그아웃                POST /api/auth/logout

채팅방 생성             POST /api/rooms
채팅방 목록 조회         GET  /api/rooms
특정 채팅방 정보 조회     GET  /api/rooms/{roomId}

채팅방 초대             POST /api/rooms/{roomId}/invite
초대 받은 목록 확인       GET  /api/invitations
초대 수락 (채팅방 입장)    POST /api/invitations/{inviteId}/accept
```