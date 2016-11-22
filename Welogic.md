weblogic不能自动部署时，需手动检查config.xml是否有自动布置的标签元素，若无，则需要添加
> `<app-deployment>`
>     `<name>default</name>`
>     `<target>AdminServer</target>`
>     `<module-type>war</module-type>`
>     `<source-path>autodeploy\default</source-path>`
>     `<security-dd-model>DDOnly</security-dd-model>`
>     `<staging-mode>nostage</staging-mode>`
> `</app-deployment>`