Welcome to the sunfy wiki!

# Struts 
### Struts JSP页面如何展示国际化资源属性
    <s:property value="%{getText('feedback.list.solved.'+#element.solved, getText('feedback.list.noValue'))}" />

### Struts页面处理百分比
    <s:property value="getText('{0,number,##0.0%}',{#element.usefulRate})"/>

### Struts日期时间格式化
    <s:date name="#element.createTime" format="yyyy-MM-dd HH:mm:ss"/>

# SQL / mysql
### SQL统计数量 分类统计
    select  sClass 班级,count(*)  班级学生总人数,
    sum(case when sGender=0 then 1 else 0 end)  该班级女生人数,   
    sum(case when sGender=0 then 1 else 0 end)*1.0/count(*) 该班级女生所占比例,  
    sum(case when sGender=1 then 1 else 0 end)  该班级男生人数,  
    sum(case when sGender=1 then 1 else 0 end)*1.0 /count(*) 该班级男生所占比例    
    from student GROUP BY sClass ORDER BY sClass asc 

# 命令 （Linux/Windows）
### Linux命令：sort xargs find 
    find ./ -type f -exec md5sum {} \; | sort -k 2  > logdir/dir1.txt
    ls *.zip | xargs -n1 unzip
    find . -name '*.zip' -exec unzip {} \;
  
    find / /path/home/ -o /path/root -prune -nouser -type f -exec ls -l {} \;
    find . \( -name classes -o -name conf \) -prune -o ! -name "*.zip" -type f -print