user:
user_id(固定)
name(可變更)
email(固定)
password(可變更)
auth(可變更)(管理者限定)


project_user_relation:
project_id,
user_id,
user_auth,


project_issue_relation:
project_id,
issue_id


project:
project_id(固定)
subject(可變更)
create_time(固定)
description(可變更)
visible:public,private(可變更)
state:normal,close,disable(test_project)(可變更)
