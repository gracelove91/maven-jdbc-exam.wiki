
# 프로그램 설명 :
 jdbc, maven, mysql을 이용해서 connectdb데이터베이스 - Role 테이블의 입력/수정/삭제/조회 하는 예제프로그램입니다.

# Role 테이블의 구조.
```
 mysql> desc role;
+-------------+--------------+------+-----+---------+-------+
| Field       | Type         | Null | Key | Default | Extra |
+-------------+--------------+------+-----+---------+-------+
| role_id     | int(11)      | NO   | PRI | NULL    |       |
| description | varchar(100) | YES  |     | NULL    |       |
+-------------+--------------+------+-----+---------+-------+
2 rows in set (0.01 sec)

mysql> select * from role;
+---------+-----------------+
| role_id | description     |
+---------+-----------------+
|     100 | Developer       |
|     101 | Researcher      |
|     102 | Project manager |
+---------+-----------------+
```
# Role.java
```
public class Role {
	private Integer roleId;
	private String description;
	
	
	public Role(Integer roleId, String description) {
		super();
		this.roleId = roleId;
		this.description = description;
	}
	
	public Integer getRoleId() {
		return roleId;
	}
	public void setRoleId(Integer roleId) {
		this.roleId = roleId;
	}
	public String getDescription() {
		return description;
	}
	public void setDescription(String description) {
		this.description = description;
	}
	
	@Override
	public String toString() {
		return "Role [roleId=" + roleId + ", description=" + description + "]";
	}
	
}
```
> private Integer roleId;
>> Role테이블의 필드값인 role_id 입니다.
* private String description;
* public Role(Integer roleId, String description)
* public Integer getRoleId()
* public void setRoleId(Integer roleId)
* public String getDescription()
* setDescription(String description)
* public String toString()


