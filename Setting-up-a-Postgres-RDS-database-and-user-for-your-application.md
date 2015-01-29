

```sql
CREATE USER #{node['app_name']};
ALTER ROLE #{node['app_name']} ENCRYPTED PASSWORD '#{app_data['postgres']['app_password']}';
CREATE DATABASE #{node['app_name']}_#{app_data['rails_env']};
GRANT ALL PRIVILEGES ON DATABASE #{node['app_name']}_#{app_data['rails_env']} to #{node['app_name']};
```