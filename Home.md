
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
# /jdbcexam2/src/main/java/kr/or/connet/jdbcexam2/dto/Role.java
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

> private String description;
>> Role테이블의 필드값인 description 입니다.

> public Role(Integer roleId, String description)
>> Role의 생성자입니다

> public Integer getRoleId()
>> Role객체의 필드인 roleId를 리턴해줍니다

> public String getDescription()
>> Role 객체의 필드인 description을 리턴해줍니다.

> public String toString()
>> Object의 메소드인 toString을 오버라이드해서 호출했을 때 Role에 대한 정보를 문자열로 리턴해줍니다.

> public void setRoleId(Integer roleId)
>> Role 객체의 RoleId 값을 저장합니다만.. 필요없을 듯합니다. (Role 테이블의 role_id는 프라이머리키, 생성자를 이용해 생성한 후에는 건드릴 필요가 없기에..확실하지 않으니 더 알아봐야할 듯 합니다. )

> setDescription(String description)
>> Role 객체의 Description 값을 저장합니다만.. 필요없을 듯합니다. (역시 생성자로 Role를 생성한 후에는 update 쿼리문 같이 새로 값을 수정하는 거라면, dao 클래스를 이용해 쿼리문을 수행하기 때문에.. 확실치 않으니 역시 또 더 알아보겠습니다.)



