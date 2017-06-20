Add the following resources to the $TOMCAT_HOME/conf/context.xml.

### For H2

`<Resource name="jdbc/base_tool_account_jndi" auth="Container" type="javax.sql.DataSource" maxActive="100" maxIdle="30" maxWait="10000"`
                      `username="sa" password="" driverClassName="org.h2.Driver" url="jdbc:h2:~/account_iztool"/>`

 `<Resource name="jdbc/base_tool_jndi" auth="Container" type="javax.sql.DataSource" maxActive="100" maxIdle="30" maxWait="10000"`
                                `username="sa" password="" driverClassName="org.h2.Driver" url="jdbc:h2:~/iztool"/>`

### For MYSQL

`<Resource name="jdbc/base_tool_account_jndi" auth="Container" type="javax.sql.DataSource" maxActive="100" maxIdle="30" maxWait="10000"`
                      `username="XX" password="XX" driverClassName="com.mysql.jdbc.Driver" url="jdbc:mysql://localhost:3306/account_iztool"/>`

 `<Resource name="jdbc/base_tool_jndi" auth="Container" type="javax.sql.DataSource" maxActive="100" maxIdle="30" maxWait="10000"`
                                `username="XX" password="XX" driverClassName="com.mysql.jdbc.Driver" url="jdbc:mysql://localhost:3306/iztool"/>`








