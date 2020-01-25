## หน้า Webboard - Home
**Description:** แสดง post ทั้งหมดที่มีในระบบโดยสามารถ filter isFeatured (post ที่ admin เลือก), category 
และเรียงตาม create time, views. Like, comment ได้

**API Spec**

**GET: /webboard?filter……….**

**Response:**
List ของ post ทั้งหมดประกอบไปด้วย ซึ่งแต่ละ post จะประกอบไปด้วย

```json
{
 "category_id": 1,
 "cover_image_url": "string",
 "created_at": "string",
 "view_count": 9,
 "like_count": 9,
 "title": "string",
 "description": "string",
 "author": UserObject
}
```


## หน้า Webboard - Category
ทำเหมือน ๆ กับ category ของ exam และ news