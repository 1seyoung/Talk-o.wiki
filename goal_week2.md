# 🗓️ Week 2 – 주간 목표

## 이번 주 개발 목표

- 채팅방 초대 기능 중심의 전체 흐름 구현

### 1. 기능 구현 목표
- 회원가입 및 로그인 API 구현 (비밀번호 해싱 포함)
- 채팅방 생성 및 조회 API 구현
- 채팅방 초대 기능 설계 및 API 개발
- 초대 수락 시 채팅방 입장 처리

### 2. 이번주 개발해야 하는 API

```
회원가입               POST   /api/member/signup
로그인                 POST   /api/auth/login
로그아웃               POST   /api/auth/logout

채팅방 생성             POST   /api/rooms
채팅방 목록 조회         GET    /api/rooms
특정 채팅방 정보 조회     GET    /api/rooms/{roomId}

채팅방 초대             POST   /api/rooms/{roomId}/invite
초대 받은 목록 확인       GET    /api/invitations
초대 수락 (입장)         POST   /api/invitations/{inviteId}/accept
```

### 3. 데이터베이스 설계 확정
- 테이블: `users`, `chatrooms`, `room_members`, `invitations`
- 관계:
  - 한 유저는 여러 채팅방 참여 가능 (`room_members`)
  - 초대는 `inviter`, `invitee`, `chatroom` 관계로 구성
  - 초대 상태는 `pending`, `accepted`, `rejected`


```sql
-- 데이터베이스 생성
CREATE DATABASE IF NOT EXISTS chat_application;
USE chat_application;

-- 사용자 테이블 생성
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NULL ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 채팅방 테이블 생성
CREATE TABLE chatrooms (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NULL ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 채팅방 멤버십 테이블 생성
CREATE TABLE room_members (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    chatroom_id INT NOT NULL,
    role VARCHAR(20) NOT NULL COMMENT '방장, 일반 사람, 봇 등의 역할',
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY unique_user_room (user_id, chatroom_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (chatroom_id) REFERENCES chatrooms(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 초대 테이블 생성
CREATE TABLE invitations (
    id INT AUTO_INCREMENT PRIMARY KEY,
    chatroom_id INT NOT NULL,
    inviter_id INT NOT NULL COMMENT '초대한 사람',
    invitee_id INT NOT NULL COMMENT '초대받은 사람',
    status ENUM('pending', 'accepted', 'rejected') NOT NULL DEFAULT 'pending',
    invited_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    responded_at TIMESTAMP NULL,
    INDEX idx_invite_status (chatroom_id, invitee_id, status),
    FOREIGN KEY (chatroom_id) REFERENCES chatrooms(id) ON DELETE CASCADE,
    FOREIGN KEY (inviter_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (invitee_id) REFERENCES users(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```


### 4. 브랜치 전략
```
main
├── week2
└── feat/login(기능별 브랜치 자유 생성)
```

> 월요일까지 기능 구현 마무리 후 → `week2` → `main` PR 생성  
> 월요일 PR 올리고 링크 공유 / 화요일 코드 리뷰(스터디 진행)
