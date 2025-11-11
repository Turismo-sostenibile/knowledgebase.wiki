# Playtalia Database Schema (Refined)

## Tables Overview
All table names and field names are in English. Primary keys are marked **PK**, and foreign keys **FK**.  
Field types are indicative (SQL standard).

---

### **City**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| name | VARCHAR(255) |  |
| region | VARCHAR(255) |  |
| province | VARCHAR(255) |  |
| postal_code | VARCHAR(20) |  |
| latitude | DECIMAL(10,6) |  |
| longitude | DECIMAL(10,6) |  |
| population | INT |  |

---

### **PointOfInterest**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| city_id | UUID | **FK → City.id** |
| name | VARCHAR(255) |  |
| latitude | DECIMAL(10,6) |  |
| longitude | DECIMAL(10,6) |  |
| entry_fee | DECIMAL(10,2) |  |
| opening_time | TIME |  |
| closing_time | TIME |  |

---

### **LocalBusiness**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| city_id | UUID | **FK → City.id** |
| type | VARCHAR(255) |  |
| name | VARCHAR(255) |  |
| latitude | DECIMAL(10,6) |  |
| longitude | DECIMAL(10,6) |  |
| opening_time | TIME |  |
| closing_time | TIME |  |

---

### **User**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| username | VARCHAR(255) | UNIQUE |
| email | VARCHAR(255) | UNIQUE |
| password_hash | VARCHAR(255) |  |
| registration_date | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |
| latitude | DECIMAL(10,6) | nullable |
| longitude | DECIMAL(10,6) | nullable |

---

### **Riddle**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| text | TEXT |  |

---

### **Reward**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| description | TEXT |  |
| image_url | VARCHAR(500) | nullable |
| discount_percentage | DECIMAL(5,2) | nullable |

---

### **WikiPage**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| title | VARCHAR(255) |  |
| content | TEXT |  |
| created_at | TIMESTAMP |  |
| updated_at | TIMESTAMP |  |
| author_id | UUID | **FK → User.id** |
| topic_id | UUID | **FK → Topic.id** |

---

### **Topic**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| name | VARCHAR(255) |  |

---

### **WikiLink**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| from_page_id | UUID | **FK → WikiPage.id** |
| to_page_id | UUID | **FK → WikiPage.id** |

---

### **Community**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| name | VARCHAR(255) |  |

**Relations:** Many-to-Many with `LocalBusiness` (CommunityBusinesses).

---

### **Event**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| name | VARCHAR(255) |  |
| place_id | UUID | **FK → Place.id** |
| organizer | VARCHAR(255) |  |
| start_date | DATETIME |  |
| end_date | DATETIME |  |

---

### **Place**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| type | VARCHAR(100) | ENUM('business', 'poi', 'street') |
| reference_id | UUID | FK to referenced entity |

---

### **Inventory**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| user_id | UUID | **FK → User.id** |

**Relations:** Many-to-Many with `Reward` (InventoryRewards).

---

### **Territory**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| description | TEXT |  |

---

### **Route**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| topic_id | UUID | **FK → Topic.id** |

**Relations:**  
- Many-to-Many with `Place` (RoutePlaces)  
- Many-to-Many with `LocalBusiness` (RouteBusinesses)

---

### **Subtopic**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| name | VARCHAR(255) |  |
| topic_id | UUID | **FK → Topic.id** |

---

### **Mission**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| text | TEXT |  |

---

### **Profile**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| user_id | UUID | **FK → User.id** |
| bio | TEXT | nullable |

**Relations:** One-to-One with `Inventory`.

---

### **TravelDiary**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| user_id | UUID | **FK → User.id** |
| entries | JSON | list of route history |

---

### **Attachment**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| url | VARCHAR(500) |  |
| entity_type | VARCHAR(100) | ENUM('poi','reward','city','business',...) |
| entity_id | UUID | FK polymorphic reference |

---

### **Feedback**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| user_id | UUID | **FK → User.id** |
| text | TEXT |  |
| rating | INT | nullable |

---

### **Leaderboard**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| scope | VARCHAR(50) | ENUM('global','territory','route') |
| last_updated | TIMESTAMP |  |

---

### **Answer**
| Field | Type | Notes |
|--------|------|-------|
| id | UUID | **PK** |
| text | TEXT |  |
| riddle_id | UUID | **FK → Riddle.id** |

---

## Many-to-Many Join Tables

| Table | Relationship |
|--------|---------------|
| CommunityBusinesses | Community ↔ LocalBusiness |
| InventoryRewards | Inventory ↔ Reward |
| RoutePlaces | Route ↔ Place |
| RouteBusinesses | Route ↔ LocalBusiness |