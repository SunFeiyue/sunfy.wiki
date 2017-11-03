Welcome to the sunfy wiki!

# Struts 
### Struts JSP页面如何展示国际化资源属性
    <s:property value="%{getText('feedback.list.solved.'+#element.solved, getText('feedback.list.noValue'))}" />

### Struts页面处理百分比
    <s:property value="getText('{0,number,##0.0%}',{#element.usefulRate})"/>

### Struts日期时间格式化
    <s:date name="#element.createTime" format="yyyy-MM-dd HH:mm:ss"/>