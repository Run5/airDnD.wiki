# Database Schema

# sessions
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | NOT NULL, PRIMARY KEY |
| host_id        | INTEGER   | NOT NULL              |
| description    | TEXT      |                       |
| location       | STRING    |                       |
| map            | STRING    | NOT NULL              |
| party_max_size | INTEGER   | NOT NULL              |
| public         | BOOLEAN   | NOT NULL              |
| in_person      | BOOLEAN   | NOT NULL              |
| created_at     | DATETIME  | NOT NULL              |
| updated_at     | DATETIME  | NOT NULL              |

* Referenced by bookings.session_id, party_members.session_id, reviews.session_id, hosts.session_id

# hosts
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| user_id     | INTEGER   | NOT NULL, FOREIGN KEY |
| session_id  | INTEGER   | NOT NULL, FOREIGN KEY |
| created_at  | DATETIME  | NOT NULL              |
| updated_at  | DATETIME  | NOT NULL              |

* References sessions.id, users.id

# users
| Column Name    | Data Type      | Details                 |
|----------------|----------------|-------------------------|
| id             | INTEGER        | NOT NULL, PRIMARY KEY   |
| username       | STRING         | NOT NULL, UNIQUE        |
| email          | STRING         | NOT NULL, INDEX, UNIQUE |
| hashed_password| STRING, BINARY | NOT NULL                |
| created_at     | DATETIME       | NOT NULL                |
| updated_at     | DATETIME       | NOT NULL                |

* Referenced by hosts.user_id, reviews.user_id, characters.user_id 

# bookings
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| session_id  | INTEGER   | NOT NULL, FOREIGN KEY |
| day         | DATE      | NOT NULL              |
| time        | TIME      | NOT NULL              |
| weekly      | BOOLEAN   | NOT NULL              |
| created_at  | DATETIME  | NOT NULL              |
| updated_at  | DATETIME  | NOT NULL              |

* References sessions.id

# reviews
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| review      | TEXT      | NOT NULL              |
| user_id     | INTEGER   | NOT NULL, FOREIGN KEY |
| session_id  | INTEGER   | NOT NULL, FOREIGN KEY |
| created_at  | DATETIME  | NOT NULL              |
| updated_at  | DATETIME  | NOT NULL              |

* References users.id, sessions.id

# party_members
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| character_id| INTEGER   | NOT NULL, FOREIGN KEY |
| session_id  | INTEGER   | NOT NULL, FOREIGN KEY |
| created_at  | DATETIME  | NOT NULL              |
| updated_at  | DATETIME  | NOT NULL              |

* References characters.id, sessions.id

# characters
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| name        | STRING    | NOT NULL              |
| user_id     | INTEGER   | NOT NULL, FOREIGN KEY |
| level       | INTEGER   | NOT NULL              |
| created_at  | DATETIME  | NOT NULL              |
| updated_at  | DATETIME  | NOT NULL              |

* References users.id
* Referenced by party_members.character_id