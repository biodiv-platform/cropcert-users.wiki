* Delete the farmer permission first 
`delete from user_permissions where user_id in (select id from farmer where cc_code > 23)`
* Delete the farmer
`delete from farmer where cc_code > 23`
* Delete the entries from the user table
`delete from users
where id in (
	select u.id from users u left join farmer f on u.id = f.id
	where u.role = 'farmer' and f.id is null
)`
* Add new cooperative
`curl -`
