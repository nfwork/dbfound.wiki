<p>
    <span style="color: rgb(31, 73, 125); font-size: 16px;"><strong>DBFound 宗旨：解决开发技术复杂、难度高、开发速度慢等问题。提供快速、便利、高效率的开发平台。</strong></span>
</p>
<p>
    <span style="display: none; line-height: 0px;">‍</span><strong><span style="font-size: 14px;"><span style="color: rgb(31, 73, 125);">DBFound 简介：通过配置实现前端与后端的交互，实现功能强大、快捷简便的操作方式。只需配</span>置一系列的 <span style="font-size: 14px; color: rgb(31, 73, 125);">Model 实体文件，外界通过访问 Model 文件就能访问数据库，从而进行数据的增删改查。通过 jstl 标签配置就能实现强大而美观的 UI 界面。</span></span></strong>
</p>
<p>
    <strong><span style="color: rgb(31, 73, 125); font-size: 14px;">DBFound 标签分为两类：Model 实体标签 和 JSP 标签</span></strong>
</p>
<p>
    <strong><span style="color: rgb(31, 73, 125); font-size: 14px;">JSP 标签又分为： UI 标签 和 控制标签</span></strong>
</p>
<p>
    <span style="font-size: 18px;"><strong>更多请关注：<a href="https://code.google.com/p/dbfound/" rel="nofollow">https://code.google.com/p/dbfound/</a></strong></span>
</p>
<p>
    <strong><span style="font-size: 18px;">演示环境：&nbsp;<a href="http://www.oschina.net/code/snippet_448179_38994" target="_blank" rel="nofollow">演示demo下载</a></span></strong>
</p>
<p>
    <strong><span style="color: rgb(31, 73, 125); font-size: 14px;"><br/></span></strong>
</p>
<h1>
    一、平台搭建 案例演示
</h1>
<p>
    新建一个 web项目，如下图所示目录结构部署 DBFound 框架。
</p>
<p>
    Model 实体文件的跟目录为 WEB-INF 下面的 model 文件夹。dbfound-conf.xml 放在
</p>
<p>
    WEB-INF 下。DBFoundUI 放在 WebRoot 下。如下图：
</p>
<p style="text-align: center;">
    <img src="http://static.oschina.net/uploads/space/2014/0929/092412_MeWd_448179.jpg"/>
</p>
<h2>
    1.1 UI界面实例&nbsp;
</h2>
<p style="line-height: 22.5px; white-space: normal;">
    <span style="font-size: 12.5px;">UI布局提供八大UI组件：grid、form、buttonGroup、tab、panel、tree、treeGrid、menu。</span>
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <span style="font-size: 12.5px;">下图为简单的 form-button-grid 布局，<span style="line-height: 22.5px;">注：对于复杂布局，建议先用div布局，然后用组件填充。标签与原生html兼容</span></span>
</p>
<p style="line-height: 22.5px; white-space: normal;">
    实现代码如下：
</p>
`<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:form id=&quot;queryForm&quot; title=&quot;角色查询&quot; labelWidth=&quot;80&quot;&gt;`
    `&lt;d:line columnWidth=&quot;0.33&quot;&gt;`
        `&lt;d:field name=&quot;role_code&quot; upper=&quot;true&quot; width=&quot;180&quot; editor=&quot;textfield&quot; prompt=&quot;角色编号&quot;/&gt;`
        `。 。 。 。 。 。 。 。 。 。 。 。 。`
    `&lt;/d:line&gt;`
    `&lt;d:line columnWidth=&quot;0.33&quot;&gt;`
        `&lt;d:field name=&quot;timefrom&quot; width=&quot;180&quot; editor=&quot;datefield&quot; prompt=&quot;创建日期从&quot; /&gt;`
        `&lt;d:field name=&quot;timeto&quot; width=&quot;180&quot; editor=&quot;datefield&quot; prompt=&quot;创建日期到&quot; /&gt;`
    `&lt;/d:line&gt;`
`&lt;/d:form&gt;`

`&lt;d:buttonGroup&gt;`
    `&lt;d:button id=&quot;query&quot; title=&quot;查询&quot; click=&quot;query&quot; /&gt;`
    `&lt;d:button title=&quot;重置&quot; click=&quot;reset&quot; /&gt;`
`&lt;/d:buttonGroup&gt;`

`&lt;d:grid id=&quot;roleGrid&quot; isCellEditable=&quot;isCellEditable&quot; queryForm=&quot;queryForm&quot; model=&quot;sys/role&quot; &gt;`
    `&lt;d:toolBar&gt;`
        `&lt;d:gridButton type=&quot;add&quot;/&gt;`
        `&lt;d:gridButton type=&quot;save&quot;/&gt;`
        `&lt;d:gridButton type=&quot;delete&quot; /&gt;`
    `&lt;/d:toolBar&gt;`
    `&lt;d:columns&gt;`
        `。 。 。 。 。`
        `&lt;d:column name=&quot;create_date&quot; prompt=&quot;创建时间&quot; width=&quot;120&quot; /&gt;`
        `&lt;d:column name=&quot;last_update_date&quot; prompt=&quot;最后修改时间&quot; width=&quot;120&quot; /&gt;`
        `&lt;d:column name=&quot;last_update_user&quot; prompt=&quot;最后经手人&quot; width=&quot;150&quot; /&gt;`
    `&lt;/d:columns&gt;`
`&lt;/d:grid&gt;</pre>`
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    界面效果预览
</p>
<p style="line-height: 22.5px; white-space: normal; text-align: center;">
    <img src="http://static.oschina.net/uploads/space/2014/0929/092958_KZss_448179.jpg"/>
</p>
<h2>
    1.2 Model实体文件query实例演示<br/>
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;?xml version=&quot;2.0&quot; encoding=&quot;UTF-8&quot;?&gt;
&lt;model xmlns=&quot;http://dbfound.googlecode.com/model&quot; xmlns:xsi=&quot;http://www.w3.org/2001/XMLSchema-instance&quot; xsi:schemaLocation=&quot;http://dbfound.googlecode.com/model https://dbfound.googlecode.com/svn/tags/v2/model.xsd&quot;&gt;
    &lt;query&gt;
		&lt;sql&gt;
		 &lt;![CDATA[
			SELECT
				u.user_id,
				u.user_name,
				u.role_id,
				u.user_code,
				u.status,
				DATE_FORMAT(u.create_date,&#39;%Y-%m-%d&#39;) create_date,
				DATE_FORMAT(u.last_update_date,&#39;%Y-%m-%d&#39;) last_update_date,
				(select CONCAT(CONCAT(user_code,&#39;-&#39;),user_name) from sys_user where user_id =u.last_update_by) last_update_user,
				u.create_date date,
				u.password
			FROM SYS_USER u
			#WHERE_CLAUSE#
			order by u.user_code
		 ]]&gt;
		&lt;/sql&gt;
		&lt;filter name=&quot;timefrom&quot; express=&quot;create_date &amp;gt;= ${@timefrom}&quot; /&gt;
		&lt;filter name=&quot;timeto&quot; express=&quot;create_date &amp;lt;= ${@timeto}&quot; /&gt;
		&lt;filter name=&quot;user_code&quot; express=&quot;user_code like &#39;#{@user_code}&#39;&quot; /&gt;
		&lt;filter name=&quot;user_name&quot; express=&quot;user_name like ${@user_name}&quot; /&gt;
		&lt;filter name=&quot;role_id&quot; express=&quot;role_id = ${@role_id}&quot; /&gt;
		&lt;filter name=&quot;status_code&quot; express=&quot;status = ${@status_code}&quot; /&gt;
	&lt;/query&gt;
&lt;/model&gt;</pre>
<p></p>
<p>
    上述为一个查询 表 fnd_teacher 的一个 model 文件,目录：model/sys/user.xml，有六<span style="font-size: 12.5px;">个过滤条件 timefrom、timeto、user_code、user_name、role_id、status_code。当前台传入这些参数时，过滤条件生效。</span>
</p>
<p>
    我们可以通过 http://localhost:8080/dbfound/sys/user.query访问。<span style="font-size: 12.5px;">得到如同下图的 json 数据。执行 sql 自动根据传输过来的参数，拼接过滤条件。</span>
</p>
<p style="text-align: center;">
    <span style="font-size: 12.5px;"><img src="http://static.oschina.net/uploads/space/2014/0929/092556_Ki9C_448179.jpg"/></span>
</p>
<p>
    <br/>
</p>
<h2>
    1.3 Model实体文件execute 实例演示
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;?xml version=&quot;2.0&quot; encoding=&quot;UTF-8&quot;?&gt;
&lt;model xmlns=&quot;http://dbfound.googlecode.com/model&quot; xmlns:xsi=&quot;http://www.w3.org/2001/XMLSchema-instance&quot; xsi:schemaLocation=&quot;http://dbfound.googlecode.com/model https://dbfound.googlecode.com/svn/tags/v2/model.xsd&quot;&gt;
    &lt;execute name=&quot;add&quot;&gt;
        &lt;param name=&quot;teacher_code&quot; dataType=&quot;varchar&quot; /&gt;
        &lt;param name=&quot;teacher_name&quot; dataType=&quot;varchar&quot; /&gt;
        &lt;param name=&quot;email&quot; dataType=&quot;varchar&quot; /&gt;
        &lt;param name=&quot;telphone_num&quot; dataType=&quot;varchar&quot; /&gt;
        &lt;param name=&quot;user_id&quot; dataType=&quot;number&quot; scope=&quot;session&quot; /&gt;
        &lt;sqls&gt;
            &lt;executeSql&gt;
                &lt;![CDATA[
                    INSERT INTO fnd_teacher
                            (teacher_code,
                            teacher_name,
                            email,
                            telphone_num,
                            create_by,
                            last_update_by,
                            create_date,
                            last_update_date)
                    VALUES (${@teacher_code},
                            ${@teacher_name},
                            ${@email},
                            ${@telphone_num},
                            ${@user_id},
                            NOW(),
                            NOW())
                  ]]&gt;
            &lt;/executeSql&gt;
        &lt;/sqls&gt;
    &lt;/execute&gt;
&lt;/model&gt;</pre>
<p></p>
<p>
    上述为一个添加表 fnd_teacher 的一个 model 文件,目录： model/fnd/teacherAdd.xml，参<span style="font-size: 12.5px;">数前台传入，用${@参数名}获取。我们可以通过 http://localhost:8080/dbfound/fnd/teacherAdd.execute!add 访问。得到一个 json 的反馈对象，告知是否操作成功。</span>
</p>
<p>
    <span style="font-size: 12.5px;"><br/></span>
</p>
<p>
    <strong><span style="color: rgb(255, 0, 0);">*****注解</span></strong>
</p>
<p>
    <strong><span style="color: rgb(255, 0, 0);">fnd/teacherAdd 表示访问 model 目下下面 fnd 子目录下面的 teacherAdd.xml。</span></strong>
</p>
<p>
    <strong><span style="color: rgb(255, 0, 0);">.execute 说明访问 execute 对象。</span></strong>
</p>
<p>
    <strong><span style="color: rgb(255, 0, 0);">!add 表示访问 名为 add 的 execute 对象。</span></strong>
</p>
<p>
    <strong><span style="color: rgb(255, 0, 0);">******</span></strong>
</p>
<p>
    <br/>
</p>
<h1>
    二、jsp UI标签详细API
</h1>
<h2>
    2.1 网格容器grid
</h2>
<pre class="brush:html;toolbar: true; auto-links: false;">&lt;d:grid id=&quot;userGrid&quot; title=&quot;用户列表&quot; height=&quot;365&quot; queryUrl=&quot;sys/user.do!query&quot; isCellEditable=&quot;isCellEditable&quot; queryForm=&quot;queryForm&quot; autoQuery=&quot;true&quot; &gt;
	&lt;d:toolBar&gt;
		&lt;d:gridButton type=&quot;add&quot; afterAction=&quot;initDefaultValue&quot;/&gt;
		&lt;d:gridButton type=&quot;save&quot; action=&quot;sys/user.do!save&quot; /&gt;
		&lt;d:gridButton type=&quot;delete&quot; action=&quot;sys/user.do!delete&quot; /&gt;
	&lt;/d:toolBar&gt;
	&lt;d:columns&gt;
		&lt;d:column name=&quot;user_code&quot; sortable=&quot;true&quot; upper=&quot;true&quot; required=&quot;true&quot; editor=&quot;textfield&quot; prompt=&quot;用户编号&quot; width=&quot;120&quot; /&gt;
		&lt;d:column name=&quot;user_name&quot; sortable=&quot;true&quot; required=&quot;true&quot; editor=&quot;textfield&quot; prompt=&quot;用户名&quot; width=&quot;120&quot; /&gt;
		&lt;d:column name=&quot;password&quot; required=&quot;true&quot; editor=&quot;password&quot; prompt=&quot;密码&quot; width=&quot;120&quot; /&gt;
		&lt;d:column name=&quot;role_id&quot; editor=&quot;combo&quot; options=&quot;roleStore&quot; displayField=&quot;role_name&quot; valueField=&quot;role_id&quot; prompt=&quot;角色&quot; width=&quot;140&quot; /&gt;
		&lt;d:column name=&quot;status&quot; required=&quot;true&quot; editor=&quot;combo&quot; options=&quot;statusStore&quot; displayField=&quot;status_name&quot; valueField=&quot;status_code&quot; prompt=&quot;状态&quot; width=&quot;100&quot; /&gt;
		&lt;d:column name=&quot;create_date&quot; prompt=&quot;创建日期&quot; width=&quot;110&quot; /&gt;
		&lt;d:column name=&quot;last_update_user&quot; prompt=&quot;最后经手人&quot; width=&quot;110&quot; /&gt;
	&lt;/d:columns&gt;
&lt;/d:grid&gt;</pre>
<p></p>
<p>
    <span style="font-size: 14px;">Grid效果预览：</span>
</p>
<p style="text-align: center;">
    <span style="font-size: 14px;"><img src="http://static.oschina.net/uploads/space/2014/0929/093553_zCYP_448179.jpg"/></span>
</p>
<p>
    <span style="font-size: 14px;">扩展Ext gridPanel对象函数：</span>
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">function userGrid.query(); //grid 数据加载
function userGrid.addLine(json,autoCommit); //grid 添加一行，
//json 为数据,autoCommit 是否提交修改
function userGrid.getCurrentRecordData(); //得到当前行记录，返回 json 对象
function userGrid.setCurrentRecordData(json); //设置当前行数据，并且提交修改
function userGrid.initCurrentRecordData(json); //设置当前行数据，不提交修改
function userGrid.getSelectionsData(returnJson);
//选中的行记录，当参数为 true 时返回 Object 数组，false 返回 String 字符串
function userGrid.getModifiedData(returnJson);
//发生修改的行记录，当参数为 true 时返回 Object 数组，false 返回 String 字符串
function userGrid.getSelectionsModifiedData(returnJson);
//选中并且修改的记录，当参数为 true 时返回 Object 数组，false 返回 String 字符串</pre>
<p></p>
<p>
    <br/>
</p>
<p>
    <strong><span style="font-size: 14px;">属 性：</span></strong>
</p>
<p>
    &nbsp;id：声明一个 grid 对象，全局唯一；
</p>
<p>
    model：绑定后台逻辑运算的 model 文件，如 sys/user；
</p>
<p>
    autoQuery :自动查询；
</p>
<p>
    queryForm：对应过滤的查询表单；
</p>
<p>
    isCellEditable： 判断单元格是否可以编辑， 对应 js 函数， 返回 true 可以编辑。
</p>
<p>
    function isCellEditable(col, row,name,record) {<span style="font-size: 12.5px;">//col 列号 row 行号 name 为列名 record 对应行记录</span><span style="font-size: 12.5px;">}</span>
</p>
<p>
    pagerSize：每页显示多少行；
</p>
<p>
    queryUrl：查询对应的服务器地址，优先级高于 model 的查询地址；
</p>
<p>
    selectable：是否可以行选择，默认为 true；
</p>
<p>
    singleSelect: 是否单行选择，默认 false
</p>
<p>
    forceFit：列是否强制占满窗体，默认 true
</p>
<p>
    viewForm：行展示 form，展示一行记录；
</p>
<p>
    title：对应标题；
</p>
<p>
    navBar: 是否显示分页工具条，默认为 true
</p>
<p>
    rowNumber：是否显示行号，默认为 true
</p>
<p>
    height：高度；
</p>
<p>
    width：宽度，不设置时 屏幕自适应；
</p>
<p>
    <br/>
</p>
<p>
    <span style="display: none; line-height: 0px;">‍</span><span style="font-size: 16px;"><strong>子标签：gridButton 定义 grid 左上角的控制按钮。</strong></span><span style="display: none; line-height: 0px;">‍</span>
</p>
<p>
    属性：id：唯一标示；
</p>
<p>
    title：对应显示文本；
</p>
<p>
    action：服务器响应 url；
</p>
<p>
    disabled：是否失效；
</p>
<p>
    icon：对应图标；
</p>
<p>
    type：用于系统内置类型，如：save，add，delete，excel
</p>
<p>
    beforeAction：响应之前调用的 js 函数，return true 继续执行。<span style="font-size: 12.5px;">type = add 类型</span>
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">function beforeAction(grid,button){
//grid 当前grid对象
//button 当前点击的button对象
}</pre>
<p></p>
<p>
    其它类型
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">function beforeAction(records,grid,button){
//records 选择的所以行记录
//grid 当前grid对象
//button 当前点击的button对象
}</pre>
<p></p>
<p>
    afterAction：响应之后调用的 js 函数，return true 继续执行
</p>
<p>
    type = add 类型
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">function afterAction(record,grid,button){
//record 新建的行记录
//grid 当前grid对象
//button 当前点击的button对象
}</pre>
<p></p>
<p>
    其它 类型
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">function afterAction(records,resObj,button){
//record 选择的所有行记录
//服务器反馈的ResponseObject对象
//button 当前点击的button对象
}</pre>
<p></p>
<p>
    <span style="font-size: 16px;"><strong><br/></strong></span>
</p>
<p>
    <span style="font-size: 16px;"><strong>子标签：column 定义 grid 对应的列。</strong></span>
</p>
<p>
    属性：id：唯一标示；
</p>
<p>
    name：对应后台取值名称；
</p>
<p>
    prompt：对应文本描述；
</p>
<p>
    sortable: 是否支持排序；
</p>
<p>
    width：对应宽度
</p>
<p>
    editor：对应编辑器（textfield,datefield,numberfield,password，
</p>
<p>
    datetimefield,combo,datetimefield,lov,lovcombo）；
</p>
<p>
    upper：是否输入大写 true 为大写，false 为不限制；
</p>
<p>
    required：是否必须；
</p>
<p>
    options：下拉列表对应的数据集，editor 为 combo 时起效。
</p>
<p>
    displayField：显示的列，editor 为 combo 时起效。
</p>
<p>
    valueField：实际值，editor 为 combo 时起效。
</p>
<p>
    mode：下拉框的数据模型是 remote 或 local
</p>
<p>
    lovUrl：lov 对应的页面。
</p>
<p>
    lovWidth：打开窗口宽度。
</p>
<p>
    lovHeight：打开窗口高度。
</p>
<p>
    editable: 对应下拉框组件<span style="color: rgb(51, 51, 51); letter-spacing: 0.5px; font-size: 12.5px; background-color: rgb(255, 255, 255);">（combo，textfield，numberfield，datefield，</span><span style="color: rgb(51, 51, 51); letter-spacing: 0.5px; font-size: 12.5px; background-color: rgb(255, 255, 255);">monthfield， datetimefield， password， checkbox， lov， lovcombo）&nbsp;</span>
</p>
<p>
    是否可手动编辑。<br/>
</p>
<p>
    align： 对其方式 center、left、right。
</p>
<p>
    sortable：是否可排序。
</p>
<p>
    allowDecimals允许为负数，对 numberfield 生效。
</p>
<p>
    allowNegative允许为小数，对 numberfield 生效。
</p>
<p>
    renderer：渲染，调用 js 函数，返回显示的值.
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">function(value, cellmeta, record, row, col, store){
//value 对应的值，record 对应行记录
}</pre>
<p></p>
<p>
    vtype: 校验类型 dbfound 内置五种类型。课根据 Ext 接口自定义。
</p>
<p>
    1.alpha //只能输入字母，无法输入其他（如数字，特殊符号等）
</p>
<p>
    2.alphanum//只能输入字母和数字，无法输入其他
</p>
<p>
    3.email//email验证，要求的格式是&quot;usc@sina.com&quot;
</p>
<p>
    4.url//url格式验证，要求的格式是http://www.sina.com
</p>
<p>
    5.ip //ip 地址
</p>
<p>
    <br/>
</p>
<h2>
    2.2 表单容器form
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">    &lt;d:form id=&quot;queryForm&quot; title=&quot;表单元素&quot; labelWidth=&quot;120&quot;&gt;
		&lt;d:line columnWidth=&quot;0.33&quot;&gt;
			&lt;d:field name=&quot;function_code&quot; editor=&quot;textfield&quot; prompt=&quot;文本输入框&quot; /&gt;
			&lt;d:field name=&quot;function_des&quot; upper=&quot;true&quot; editor=&quot;textfield&quot; prompt=&quot;强制大写文本框&quot; /&gt;
			&lt;d:field name=&quot;function_aa&quot; required=&quot;true&quot; editor=&quot;textfield&quot; prompt=&quot;必输文本框&quot; /&gt;
		&lt;/d:line&gt;
		&lt;d:line columnWidth=&quot;0.33&quot;&gt;
			&lt;d:field name=&quot;functisdf&quot; editor=&quot;numberfield&quot; prompt=&quot;数字输入框&quot; /&gt;
			&lt;d:field name=&quot;dfdrt&quot; required=&quot;true&quot; editor=&quot;numberfield&quot; prompt=&quot;必输数字框&quot; /&gt;
			&lt;d:field name=&quot;dfdrtio&quot; editor=&quot;spinnerfield&quot; prompt=&quot;spinner数字框&quot; /&gt;
		&lt;/d:line&gt;
		&lt;d:line columnWidth=&quot;0.33&quot;&gt;
		    &lt;d:field name=&quot;function_module&quot; options=&quot;moduleStore&quot; valueField=&quot;module_id&quot; displayField=&quot;module_name&quot; editor=&quot;combo&quot; prompt=&quot;下拉框&quot; /&gt;
			&lt;d:field name=&quot;function_ulesad&quot; options=&quot;moduleStore&quot; valueField=&quot;module_id&quot; displayField=&quot;module_name&quot; editor=&quot;lovcombo&quot; prompt=&quot;多选下拉框&quot; /&gt;
		    &lt;d:field name=&quot;ae&quot; editor=&quot;treecombo&quot; options=&quot;treedata&quot; displayField=&quot;area_name&quot; parentField=&quot;parent_id&quot; valueField=&quot;area_id&quot; prompt=&quot;下拉tree&quot;&gt;
			&lt;/d:field&gt;
		&lt;/d:line&gt;
		&lt;d:line columnWidth=&quot;0.33&quot;&gt;
			&lt;d:field name=&quot;funcfon_code&quot; editor=&quot;datefield&quot; prompt=&quot;日期选择框&quot; /&gt;
			&lt;d:field name=&quot;funopion_des&quot; editor=&quot;datetimefield&quot; prompt=&quot;日期时间选择框&quot; /&gt;
			&lt;d:field name=&quot;funopion_des&quot; editor=&quot;monthfield&quot; prompt=&quot;月份择框&quot; /&gt;
		&lt;/d:line&gt;
		&lt;d:line columnWidth=&quot;0.33&quot;&gt;
		    &lt;d:field name=&quot;user_name&quot; editor=&quot;lov&quot; lovUrl=&quot;modules/sys/userLov.jsp&quot; lovHeight=&quot;440&quot; lovWidth=&quot;600&quot; prompt=&quot;弹出选择框&quot;&gt;
			   &lt;d:event name=&quot;commit&quot; handle=&quot;commit&quot;&gt;&lt;/d:event&gt;
			&lt;/d:field&gt;
			&lt;d:field name=&quot;area_name&quot; editor=&quot;lov&quot; lovUrl=&quot;modules/test/treeLov.jsp&quot; lovHeight=&quot;440&quot; lovWidth=&quot;340&quot; prompt=&quot;弹出tree选择框&quot;&gt;
			   &lt;d:event name=&quot;commit&quot; handle=&quot;commit&quot;&gt;&lt;/d:event&gt;
			&lt;/d:field&gt;
			 &lt;d:field name=&quot;funcdfdik&quot; required=&quot;true&quot; emptyText=&quot;请输入文字&quot; editor=&quot;textfield&quot; prompt=&quot;为空提示&quot; /&gt;
		&lt;/d:line&gt;
		&lt;d:line columnWidth=&quot;0.33&quot;&gt;
			&lt;d:field name=&quot;funode&quot; required=&quot;true&quot; editor=&quot;password&quot; prompt=&quot;密码输入框&quot; /&gt;
			&lt;d:field name=&quot;functies&quot; editor=&quot;file&quot; prompt=&quot;文件选择文本框&quot; /&gt;
			&lt;d:field name=&quot;funcdfd&quot; readOnly=&quot;true&quot; value=&quot;hello kity&quot; editor=&quot;textfield&quot; prompt=&quot;只读框&quot; /&gt;
		&lt;/d:line&gt;
		&lt;d:line columnWidth=&quot;0.4&quot;&gt;
			&lt;d:field name=&quot;enable_flagas&quot; editor=&quot;checkboxgroup&quot; items=&quot;enableItmes&quot; prompt=&quot;多选组&quot; /&gt;
			&lt;d:field name=&quot;enable_flag&quot; editor=&quot;radiogroup&quot; items=&quot;sexItmes&quot; prompt=&quot;单选组&quot; /&gt;
		&lt;/d:line&gt;
		&lt;d:line columnWidth=&quot;1&quot;&gt;
			&lt;d:field name=&quot;endf&quot; height=&quot;70&quot; anchor=&quot;95.5%&quot; editor=&quot;textarea&quot; prompt=&quot;大文本输入框&quot; /&gt;
		&lt;/d:line&gt;
		&lt;d:line columnWidth=&quot;1&quot;&gt;
			&lt;d:field name=&quot;htmle&quot; anchor=&quot;95.5%&quot; editor=&quot;htmleditor&quot; prompt=&quot;html文本输入框&quot; /&gt;
		&lt;/d:line&gt;
		&lt;d:toolBar&gt;
		    &lt;d:formButton title=&quot;保存&quot; icon=&quot;DBFoundUI/images/save.gif&quot; action=&quot;job/jobHeader.execute!add&quot; afterAction=&quot;afterSave&quot;/&gt;
		    &lt;d:formButton title=&quot;重置&quot; beforeAction=&quot;reset&quot; action=&quot;&quot; /&gt;
		&lt;/d:toolBar&gt;
	&lt;/d:form&gt;</pre>
<p></p>
<p>
    Form效果预览：
</p>
<p style="text-align: center;">
    <img src="http://static.oschina.net/uploads/space/2014/0929/094019_2AuY_448179.jpg"/>
</p>
<p>
    扩展对象函数：
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">function viewForm.setData(json); //给 formPanel 设置数据，扩展了隐藏域
function viewForm.getData(); //得到 formPanel 的数据，包括隐藏域
function viewForm.reset(); //重置 formPanel
function viewForm.clear(); //清空 formPanel
function $D.setFieldReadOnly(filedId, status); //设置字段是否只读</pre>
<p></p>
<p>
    <br/>
</p>
<p>
    <strong><span style="font-size: 14px;">属 性：&nbsp;</span></strong>
</p>
<p>
    id：声明一个 form对象，全局唯一；
</p>
<p>
    labelWidth: 输入框说明文字宽度；
</p>
<p>
    title：标题；
</p>
<p>
    fileUpload：是否文件上传 form；
</p>
<p>
    width：宽度，不设置时 自适应；
</p>
<p>
    height：高度；
</p>
<p>
    子标签：field 定义 form对应的输入框。
</p>
<p>
    属性：id：唯一标示；
</p>
<p>
    name：对应后台取值名称；
</p>
<p>
    prompt：对应文本描述；
</p>
<p>
    width：对应宽度，px 为单位；
</p>
<p>
    anchor：对应宽度百分比，当没有设置 width 时生效。
</p>
<p>
    editor：对应编辑器（combo，textfield，numberfield，datefield，
</p>
<p>
    monthfield， datetimefield， htmleditor， textarea， password， file， checkbox， lov， lovcombo） ；
</p>
<p>
    lovUrl：lov 对应的页面。
</p>
<p>
    lovWidth：打开窗口宽度。
</p>
<p>
    lovHeight：打开窗口高度。
</p>
<p>
    hidden：是否为隐藏列；
</p>
<p>
    hideLabel：是否为隐藏标签；
</p>
<p>
    upper：是否输入大写 true 为大写，false 为不限制；
</p>
<p>
    required：是否必须；
</p>
<p>
    emptyText：为空时显示内容；
</p>
<p>
    readOnly：是否只读；
</p>
<p>
    options：下拉列表对应的数据集，editor 为 combo 时起效。
</p>
<p>
    displayField：显示的列，editor 为 combo 时起效。
</p>
<p>
    valueField：实际值，editor 为 combo 时起效。
</p>
<p>
    hiddenField：隐藏字段，对应 combo 的实际值。
</p>
<p>
    checkedValue：复选框选中时值是多少，默认为 Y。
</p>
<p>
    allowDecimals：是否允许为小数，对 numberfield 生效。
</p>
<p>
    allowNegative：是否允许为负数，对 numberfield 生效。
</p>
<p>
    vtype: 校验类型 dbfound 内置五种类型。课根据 Ext 接口自定义。
</p>
<p>
    1.alpha //只能输入字母，无法输入其他（如数字，特殊符号等）
</p>
<p>
    2.alphanum//只能输入字母和数字，无法输入其他
</p>
<p>
    3.email//email验证，要求的格式是&quot;usc@sina.com&quot;
</p>
<p>
    4.url//url格式验证，要求的格式是http://www.sina.com
</p>
<p>
    5.ip //ip 地址
</p>
<p>
    <br/>
</p>
<p>
    <span style="font-size: 16px;"><strong>子标签：formButton 定义 form 下面的控制按钮。</strong></span>
</p>
<p>
    属性：id：唯一标示；
</p>
<p>
    title：对应显示文本；
</p>
<p>
    disabled：是否失效；
</p>
<p>
    action：服务器响应 url；
</p>
<p>
    icon：对应图标；
</p>
<p>
    beforeAction：响应之前调用的 js 函数，return true 继续执行
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">function beforeAction(data,form,button){
    //data form中的数据
    //form 当前form对象
    //button 当前点击的button对象
}</pre>
<p></p>
<p>
    afterAction：响应之后调用的 js 函数
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">function afterAction(res,data,form,button){
    //res服务器返回对象
    //record 选择的当前行记录
    //grid 当前grid对象
    //button 当前点击的button对象
}</pre>
<p></p>
<p>
    <br/>
</p>
<h2>
    2.3 树tree
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:dataSet id=&quot;treedata&quot; modelName=&quot;test/tree&quot;&gt;&lt;/d:dataSet&gt;
&lt;d:tree id=&quot;tree&quot; title=&quot;树测试&quot; bindTarget=&quot;treedata&quot; idField=&quot;id&quot; parentField=&quot;pid&quot;
displayField=&quot;text&quot; width=&quot;300&quot; height=&quot;600&quot; /&gt;</pre>
<p></p>
<p>
    &nbsp;Tree效果预览：
</p>
<p style="text-align: center;">
    <img src="http://static.oschina.net/uploads/space/2014/0929/094157_NfHi_448179.jpg"/>
</p>
<p>
    扩展对象函数：
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">function tree.init(); //初始化树
function tree.refresh(); //刷新树
function tree.getCurrentNode(); //得到当前节点
function tree.getSelectedText(); //在有 checkbox 的情况下，得到选中节点描述。
function tree.getSelectedId(); //在有 checkbox 的情况下，得到选中节点 id。</pre>
<p></p>
<p>
    Dataset：数据集，modelName 对应后台的 model 文件。
</p>
<p>
    Tree：父子结构关系的对象，idField 和 parentField 进行关联。
</p>
<p>
    Click：单据响应事件，对应 js 函数。
</p>
<p>
    function click(node){
</p>
<p>
    // node 当前节点的信息
</p>
<p>
    // node.json 对应dataset的行记录
</p>
<p>
    }
</p>
<p>
    <br/>
</p>
<h2>
    2.4 树表treeGrid
</h2>
<p>
    treeGrid 继承 tree，对 grid 部分特性做了的相关实现。
</p>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:treeGrid id=&quot;treegrid&quot; style=&quot;width:650px;position:absolute;left:0px;margin-top:0px&quot;  autoQuery=&quot;true&quot; viewForm=&quot;viewForm&quot; queryForm=&quot;queryForm&quot; title=&quot;功能树表&quot; idField=&quot;id&quot; parentField=&quot;pid&quot; showCheckBox=&quot;true&quot; queryUrl=&quot;menu.query&quot; height=&quot;$D.getFullHeight(&#39;treegrid&#39;)&quot;&gt;
	&lt;d:toolBar&gt;
	    &lt;d:gridButton icon=&quot;DBFoundUI/images/add.gif&quot; title=&quot;添加模块&quot; beforeAction=&quot;add&quot; /&gt;
	    &lt;d:gridButton icon=&quot;DBFoundUI/images/add.gif&quot; title=&quot;添加功能&quot; beforeAction=&quot;addc&quot; /&gt;
	    &lt;d:gridButton icon=&quot;DBFoundUI/images/check.png&quot; title=&quot;选中功能&quot; beforeAction=&quot;getSelect&quot; /&gt;
	&lt;/d:toolBar&gt;
	&lt;d:columns&gt;
		&lt;d:column name=&quot;text&quot; prompt=&quot;功能名称&quot; width=&quot;150&quot;&gt;&lt;/d:column&gt;
		&lt;d:column name=&quot;id&quot; hidden=&quot;false&quot; prompt=&quot;功能id&quot; width=&quot;100&quot;&gt;&lt;/d:column&gt;
		&lt;d:column name=&quot;url&quot; prompt=&quot;对应jsp页面&quot; width=&quot;200&quot;&gt;&lt;/d:column&gt;
		&lt;d:column name=&quot;priority&quot; prompt=&quot;优先级&quot; width=&quot;100&quot;&gt;&lt;/d:column&gt;
	&lt;/d:columns&gt;
&lt;/d:treeGrid&gt;</pre>
<p></p>
<p>
    TreeGrid效果预览：
</p>
<p style="text-align: center;">
    <img src="http://static.oschina.net/uploads/space/2014/0929/094308_noDu_448179.jpg"/>
</p>
<p>
    扩展对象函数：
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">function tree.init(); //初始化树
function tree.refresh(); //刷新树
function tree.getCurrentNode(); //得到当前节点
function tree.getCurrentNodeData(); //得到当前节点数据，返回 json
function tree.setCurrentNodeData(json); //设置当前节点数据
function tree.getSelectedText(); //在有 checkbox 的情况下，得到选中节点描述。
function tree.getSelectedId(); //在有 checkbox 的情况下，得到选中节点 id。</pre>
<p></p>
<p>
    <strong><span style="font-size: 14px;">属 性：</span></strong>
</p>
<p>
    &nbsp;id：声明一个 treegrid 对象，全局唯一；
</p>
<p>
    autoQuery :自动查询；
</p>
<p>
    queryForm：对应过滤的查询表单；
</p>
<p>
    queryUrl：查询对应的服务器地址，优先级高于 model 的查询地址；
</p>
<p>
    viewForm：行展示 form，展示一行记录；
</p>
<p>
    title：对应标题；
</p>
<p>
    height：高度；
</p>
<p>
    width：宽度，不设置时 屏幕自适应；
</p>
<p>
    idField：tree 的 node id；
</p>
<p>
    parentField: tree node 的父节点 id；
</p>
<p>
    showCheckBox：是否显示选择框，默认 false；
</p>
<p>
    <br/>
</p>
<h2>
    2.5 组件tabs
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:tabs&gt; 
   &lt;d:tab height=&quot;450&quot; title=&quot;功能定义&quot;&gt;
       ........
   &lt;/d:tab&gt;
   &lt;d:tab height=&quot;450&quot; title=&quot;角色定义&quot;&gt;
       &lt;d:tree style=&quot;width:220px;position:absolute;left:0px;top:0px&quot; id=&quot;menuTree&quot; title=&quot;树测试&quot; bindTarget=&quot;treedata&quot; idField=&quot;id&quot; parentField=&quot;pid&quot; displayField=&quot;text&quot; height=&quot;440&quot; &gt;
	   &lt;/d:tree&gt;
       &lt;d:grid style=&quot;margin-left:230px;&quot;  id=&quot;roleGrid&quot; height=&quot;440&quot; model=&quot;sys/role&quot; autoQuery=&quot;true&quot; pagerSize=&quot;10&quot;&gt;
			&lt;d:toolBar&gt;
				&lt;d:gridButton type=&quot;add&quot; id=&quot;add_cmp&quot;/&gt;
				&lt;d:gridButton type=&quot;save&quot; action=&quot;test.jsp&quot;/&gt;
				&lt;d:gridButton type=&quot;delete&quot; /&gt;
			&lt;/d:toolBar&gt;
			&lt;d:columns&gt;
				&lt;d:column name=&quot;role_code&quot; required=&quot;true&quot; editor=&quot;textfield&quot; prompt=&quot;角色编号&quot; width=&quot;120&quot; /&gt;
				&lt;d:column name=&quot;role_description&quot; required=&quot;true&quot; editor=&quot;textfield&quot; prompt=&quot;描述&quot; width=&quot;150&quot; /&gt;
				&lt;d:column name=&quot;create_date&quot; prompt=&quot;创建时间&quot; width=&quot;120&quot; /&gt;
				&lt;d:column name=&quot;last_update_date&quot; prompt=&quot;最后修改时间&quot; width=&quot;120&quot; /&gt;
				&lt;d:column name=&quot;last_update_user&quot; prompt=&quot;最后经手人&quot; width=&quot;150&quot; /&gt;
			&lt;/d:columns&gt;
		&lt;/d:grid&gt;
   &lt;/d:tab&gt;
   &lt;d:tab height=&quot;450&quot; title=&quot;角色定义&quot;&gt;
       .......
   &lt;/d:tab&gt;
   &lt;d:tab height=&quot;200&quot; title=&quot;模块定义&quot;&gt;
       ........
   &lt;/d:tab&gt;
   &lt;d:tab height=&quot;480&quot; id=&quot;userDefine&quot; title=&quot;用户定义&quot; url=&quot;modules/sys/user.jsp&quot;&gt;&lt;/d:tab&gt;
&lt;/d:tabs&gt;</pre>
<p></p>
<p>
    Tab预览效果：
</p>
<p style="text-align: center;">
    <img src="http://static.oschina.net/uploads/space/2014/0929/095445_wIVF_448179.jpg"/>
</p>
<p>
    js函数扩展：
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">function $D.getTab(tabId); //得到 tab 中 iframe 对象，用于访问 ifrme 的内容</pre>
<p></p>
<p>
    <br/>
</p>
<h2>
    2.6 组件panel
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:panel height=&quot;480&quot; title=&quot;panel测试&quot;&gt;
    &lt;d:tree style=&quot;width:22%;position:absolute;&quot; id=&quot;menuTree&quot; &gt;
    &lt;/d:tree&gt;
    &lt;d:grid style=&quot;width:76.5%;position:absolute;left:22.4%&quot; id=&quot;roleGrid&quot;&gt;
    &lt;/d:grid&gt;
&lt;/d:panel&gt;</pre>
<p></p>
<p>
    Panel 为容器组件，可以在里面放在 form、grid、buttongroup、tree 等组件。
</p>
<p>
    <br/>
</p>
<h2>
    2.7 按钮button
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:buttonGroup&gt;
    &lt;d:button id=&quot;query&quot; title=&quot;查询&quot; icon=&quot;&quot; click=&quot;query&quot; /&gt;
    &lt;d:button title=&quot;重置&quot; click=&quot;reset&quot; /&gt;
&lt;/d:buttonGroup&gt;</pre>
<p></p>
<p>
    使用方法如上例
</p>
<p>
    <br/>
</p>
<h2>
    2.8 菜单menu
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:menu id=&quot;menu&quot;&gt;
&lt;d:menuItem title=&quot;添加子节点&quot; icon=&quot;DBFoundUI/images/add.gif&quot; click=&quot;say&quot;&gt;&lt;/d:menuItem&gt;
&lt;d:menuItem title=&quot;修改&quot;&gt;&lt;/d:menuItem&gt;
&lt;/d:menu&gt;</pre>
<p></p>
<pre class="brush:js;toolbar: true; auto-links: false;">function rootmenu(tree,e){
menu.showAt([e.getPageX(),e.getPageY()]);
}</pre>
<p></p>
<p>
    <br/>
</p>
<h2>
    2.9 数据集 dataStore与dataSet
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:dataSet id=&quot;roleStore&quot; modelName=&quot;sys/role&quot; name=&quot;combo&quot; /&gt;
&lt;d:dataStore id=&quot;useStore&quot; fields=&quot;user_name,user_id&quot; url=&quot;user.do&quot; /&gt;</pre>
<p></p>
<p>
    Dataset 和 datastore 都是数据存取的容器。
</p>
<p>
    Dataset 能够直接绑定一个 model 文件，进行数据的异步与同步加载。
</p>
<p>
    Datastore 绑定一个 url 连接进行异步赋值，dataProvideClass 实现同步赋值，指定一个 java 类进行赋值
</p>
<p>
    dataProvideClass 必须实现 StoreDataProvide 接口
</p>
<p>
    <br/>
</p>
<h2>
    2.10 图像报表chart
</h2>
<p>
    饼图：
</p>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:dataSet id=&quot;pieStore&quot; modelName=&quot;test/chart&quot; name=&quot;pie&quot; /&gt;
&lt;d:pieChart title=&quot;月考成绩饼图&quot; dataLabel=&quot;true&quot; bindTarget=&quot;pieStore&quot; height=&quot;450&quot;
valueField=&quot;totalnum&quot; displayField=&quot;grade&quot; /&gt;</pre>
<p></p>
<p>
    柱状图：
</p>
<pre class="brush:html;toolbar: true; auto-links: false;">&lt;script type=&quot;text/javascript&quot;&gt;
    var yAxis = [ {
        name : &#39;10月份&#39;,
        field : &#39;total_num_10&#39;
    } ,{
        name : &#39;11月份&#39;,
        field : &#39;total_num_11&#39;
    } ,{
        name : &#39;12月份&#39;,
        field : &#39;total_num_12&#39;
    }];
    
    var xAxis = {
        name : &#39;人数&#39;,
        field : &#39;grade&#39;
    };
&lt;/script&gt;

&lt;d:dataSet id=&quot;barStore&quot; modelName=&quot;test/chart&quot; name=&quot;bar&quot; /&gt;
&lt;d:barChart title=&quot;月考分析柱状图&quot; yAxis=&quot;yAxis&quot; xAxis=&quot;xAxis&quot; bindTarget=&quot;barStore&quot;
height=&quot;450&quot; /&gt;
柱状图：
&lt;d:lineChart title=&quot;月考分析折线图&quot; yAxis=&quot;yAxis&quot; xAxis=&quot;xAxis&quot; bindTarget=&quot;barStore&quot;
height=&quot;350&quot; /&gt;</pre>
<p></p>
<p>
    图像chart效果预览：
</p>
<p style="text-align: center;">
    <img src="http://static.oschina.net/uploads/space/2014/0929/095703_iRYD_448179.jpg"/>
</p>
<p>
    <br/>
</p>
<h2>
    2.11 事件event
</h2>
<p>
    目前事件支持在 field、column、grid、tree 组件中用标签定义事件。
</p>
<p>
    例一、Lov 编辑器提交时触发 commit 事件。
</p>
<pre class="brush:html;toolbar: true; auto-links: false;">&lt;d:field name=&quot;user_name&quot; editor=&quot;lov&quot; lovUrl=&quot;modules/sys/userLov.jsp&quot; &gt;
    &lt;d:event name=&quot;commit&quot; handle=&quot;commit&quot;&gt;&lt;/d:event&gt;
&lt;/d:field&gt;</pre>
<p></p>
<p>
    例二、树的节点点击时触发
</p>
<pre class="brush:html;toolbar: true; auto-links: false;">&lt;d:tree bindTarget=&quot;treedata&quot; idField=&quot;id&quot;parentField=&quot;pid&quot; &gt;
    &lt;d:event name=&quot;click&quot; handle=&quot;sayHello&quot;&gt;&lt;/d:event&gt;
&lt;/d:tree&gt;</pre>
<p></p>
<p>
    同时我们可以用 js 对 UI 对象添加事件：
</p>
<p>
    Ext.get(“treedata”).on(“click”,function(){});
</p>
<p>
    对于子对象添加事件方式，我们只能用 js 处理，如 grid 的 store 的 load 事件;
</p>
<p>
    grid.getStore().on(“load”,function(){});
</p>
<p>
    具体对象对应的有那些事件，我们可以参照 extjs 官方文档。
</p>
<p>
    <br/>
</p>
<h2>
    2.12 DBFound弹框
</h2>
<p>
    一般提示消息 $D.showMessage(message,fn);
</p>
<p>
    警告提示消息 $D.showWarning(message,fn);
</p>
<p>
    错误提示消息 $D.showError(message,fn);
</p>
<p>
    确认提示消息 $D.showConfirm(message,fn);
</p>
<p>
    参数 message 为消息，fn 为回调函数。
</p>
<p>
    模态框: $D.open(id, title, width, height, url, closeFunction);
</p>
<p>
    <br/>
</p>
<h2>
    2.13 Ajax 数据交互
</h2>
<p>
    Dbfound 数据交互， 直接支持 json 对象传递。 及 param 可以是一个多层次的 json 对象。 服务器接收到参数后，
</p>
<p>
    将数据转化为 list 的 map 形式。 服务器的数据存储见 第七章。
</p>
<p>
    传递方式有下面两种
</p>
<p>
    方式一：
</p>
<pre class="brush:js;toolbar: true; auto-links: false;"> $D.request(url,param,callback,mask,maskTitle);</pre>
<p></p>
<p>
    方式二：
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">$D.request({
    url : url,
    param : param,
    mask : mask,
    maskTitle : maskTitle,
    callback : callback
});
//url 为请求地址
//param 为 json 格式参数
//callback(resObj,response,action);回调函数 resObj 为服务器反馈对象
//mask 是否需要 mask 锁屏，默认为 false
//maskTitle 锁屏标题</pre>
<p></p>
<p>
    <br/>
</p>
<h2>
    2.14 国际化i18n
</h2>
<p>
    dbfound 提供了国际化标签接口。
</p>
<p>
    在 dbfound 标签内的多语言：采用 i18n:user.define 方式获取，如
</p>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:form id=&quot;queryForm&quot; title=&quot;i18n:user.define&quot; width=&quot;750&quot; labelWidth=&quot;80&quot;&gt;</pre>
<p></p>
<p>
    其它区域的多语言的实现方式如下：&lt;d:text value=&quot;user.define&quot;/&gt;方式获取，如
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">var a =&#39;&lt;d:text value=&quot;user.define&quot;/&gt;&#39;;
&lt;div&gt;&lt;d:text value=&quot;user.define&quot;/&gt;&lt;/div&gt;</pre>
<p></p>
<p>
    <br/>
</p>
<h2>
    2.15 dbfound布局style
</h2>
<p>
    dbfound 每个组件都提供了 style 属性，来实现布局效果。同时 dbfound ui 组件可以和
</p>
<p>
    div 混用，对应复杂的可以先用 div 布局好，然后填充。
</p>
<p>
    一、style 绝对路径布局。如下代码我们让树宽度为屏幕的49.9%，左边距为50%，上
</p>
<p>
    边距为 0 像素。
</p>
<pre class="brush:html;toolbar: true; auto-links: false;">&lt;d:tree style=&quot;width:49.9%;position:absolute;left:50%;top:0px&quot; id=&quot;menuTree&quot;&gt;
&lt;/d:tree&gt;</pre>
<p></p>
<p>
    二、div 绝对路径布局。这样达到和上面同样的效果，一般情况下我们的宽度不要达到
</p>
<p>
    100%，留一点点缓冲区对应不同浏览器的兼容性好一些。
</p>
<pre class="brush:html;toolbar: true; auto-links: false;">&lt;div style=&quot;width:49.9%;position:absolute;left:50%;top:0px&quot;&gt;
    &lt;d:tree id=&quot;menuTree&quot; &gt;
    &lt;/d:tree&gt;
&lt;/div&gt;</pre>
<p></p>
<p>
    三、混合布局。我们先用两个 div 先屏幕划分为左右两个区域。然后分别添入两个 grid。
</p>
<p>
    由于组件默认情况下左右边距都为 margin 5px，这样导致中间有了 10px 的间距，所以我们在
</p>
<p>
    右边的 grid 设置 marin-left 0px，调整边距。
</p>
<pre class="brush:html;toolbar: true; auto-links: false;">&lt;div class=&quot;dbfound-td&quot; style=&quot;width:50%;position:absolute;&quot;&gt;
    &lt;d:grid id=&quot;userGrid0&quot;
    &lt;/d:grid&gt;
    &lt;d:grid id=&quot;userGrid1&quot; &gt;
    &lt;/d:grid&gt;
&lt;/div&gt;
&lt;div style=&quot;width: 49.9%;position:absolute;left:50%&quot;&gt;
    &lt;d:grid id=&quot;userGrid2&quot; style=&quot;margin-left:0px&quot; &gt;
    &lt;/d:grid&gt;
    &lt;d:grid id=&quot;userGrid3&quot; style=&quot;margin-left:0px&quot; &gt;
    &lt;/d:grid&gt;
&lt;/div&gt;</pre>
<p></p>
<p>
    <br/>
</p>
<h1>
    三、jsp控制标签
</h1>
<pre class="brush:html;toolbar: true; auto-links: false;">&lt;%@ taglib uri=&quot;dbfound-tags&quot; prefix=&quot;d&quot;%&gt;
&lt;d:controlBody&gt;
    &lt;d:batchExecute modelName=&quot;sys/role&quot; sourcePath=&quot;table&quot;&gt;&lt;/d:batchExecute&gt;
&lt;/d:controlBody&gt;</pre>
<p></p>
<pre class="brush:html;toolbar: true; auto-links: false;">&lt;!--上述为一个简单的 jsp 控制标签实例。controlBody 声明一个独立的事务处理。在带展现层的 jsp，应该用下面这种方式声明事务。--&gt;
&lt;d:initProcedure&gt;
    &lt;d:query modelName=&quot;sys/role&quot; name=&quot;load&quot; rootPath=&quot;user_ds&quot; /&gt;
&lt;/d:initProcedure&gt;</pre>
<p></p>
<h2>
    3.1 execute标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:execute modelName=&quot;sys/role&quot; name=&quot;add&quot; sourcePath=&quot;user_ds&quot; /&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：execute 标签用于 JSP 中调用 model 实体中定义的 execute 对象。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属 性：modelName：调用那一个 model 文件
</p>
<p style="line-height: 22.5px; white-space: normal;">
    Name：调用 model 文件中的哪一个 execute 对象
</p>
<p style="line-height: 22.5px; white-space: normal;">
    sourcePath：取数据的路径
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    3.2 query 标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:query modelName=&quot;sys/role&quot; name=&quot;load&quot; rootPath=&quot;user_ds&quot; /&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：query 标签用于 JSP 中调用 model 实体中定义的 query 对象。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属 性：modelName：调用那一个 model 文件
</p>
<p style="line-height: 22.5px; white-space: normal;">
    name：调用 model 文件中的哪一个 query 对象
</p>
<p style="line-height: 22.5px; white-space: normal;">
    rootPath：取存储数据结构的路径
</p>
<p style="line-height: 22.5px; white-space: normal;">
    sourcePath：读取数据参数的路径
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    3.3 batchExecute 标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:batchExecute modelName=&quot;sys/role&quot; sourcePath=&quot;table&quot;&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：batchExecute 标签用于 JSP 中批量执行 model 实体中定义的 execute 对象。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属 性：modelName：调用那一个 model 文件；
</p>
<p style="line-height: 22.5px; white-space: normal;">
    name：调用 model 文件中的哪一个 execute 对象，当 name 不指定时根据每一行
</p>
<p style="line-height: 22.5px; white-space: normal;">
    的&quot;_status&quot;状态为判断调用那个 execute 对象，NEW 调用 add, OLD 调
</p>
<p style="line-height: 22.5px; white-space: normal;">
    用 update,没有指定状态位时调用 addOrUpdate；
</p>
<p style="line-height: 22.5px; white-space: normal;">
    sourcePath：读取数据参数的路径；
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    3.4 forward 标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:forward modelName=&quot;sys/role&quot; name=&quot;load&quot; /&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：forward标签用于 JSP 中跳转到实体中定义的 query 对象。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属 性：modelName：调用那一个 model 文件；
</p>
<p style="line-height: 22.5px; white-space: normal;">
    name：调用 model 文件中的哪一个 query 对象；
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    3.5 其它控制标签
</h2>
<p style="line-height: 22.5px; white-space: normal;">
    dbfound 继承了 jstl 标签，并做了扩展 使其支持解析 json 数据格式。
</p>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:forEach items=&quot;&quot; var=&quot;&quot; sourcePath=&quot;&quot; &gt;&lt;/d:forEach&gt;

&lt;d:if test=&quot;&quot;&gt;&lt;/d:if&gt;

&lt;d:choose&gt;
    &lt;d:when test=&quot;&quot;&gt;&lt;/d:when&gt;
    &lt;d:otherwise&gt;&lt;/d:otherwise&gt;
&lt;/d:choose&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    等等其它标签。
</p>
<h1>
    四、Model实体文件详细API
</h1>
<h2>
    4.1 model 标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;model persistenceUnit=&quot;mysql&quot; xmlns=&quot;http://dbfound.googlecode.com/model&quot;&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：Model 为最顶层 root标签 命名空间为 http://dbfound.googlecode.com/model
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属 性：persistenceUnit：用来指定使用那个数据库连接单元，
</p>
<p style="line-height: 22.5px; white-space: normal;">
    与 persistence.xml 中对应一致。可以不设置（调用默认单元）。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    子标签：&lt;param&gt; 、 &lt;execute&gt; 、 &lt;query&gt;
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    4.2param标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;param name=&quot;user_id&quot; dataType=&quot;number&quot; scope=&quot;session&quot; /&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：param 标签可以在&lt;model&gt;、&lt;execute&gt;、&lt;query&gt;中定义,作为 sql 执行的参数，
</p>
<p style="line-height: 22.5px; white-space: normal;">
    modle 中定义的参数为全局的，所有的 execute 和 query 中都能够使用。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属 性：name：必须，作为唯一标示
</p>
<p style="line-height: 22.5px; white-space: normal;">
    dataType：声明为那种数据类型（varchar、number、file）
</p>
<p style="line-height: 22.5px; white-space: normal;">
    scope： 声明从那个空间里面取值 （session、 request、 param、 page、 outParam）
</p>
<p style="line-height: 22.5px; white-space: normal;">
    sourcePath：声明取值的路径，遵循 el 表达式规范 如 session.user.id
</p>
<p style="line-height: 22.5px; white-space: normal;">
    autoSession：是否将参数放入到 session 中（true，false）
</p>
<p style="line-height: 22.5px; white-space: normal;">
    autoCookie：是否将参数放入到 cookie 中（true，false）
</p>
<p style="line-height: 22.5px; white-space: normal;">
    fileSaveType：文件是保存到数据库，还是文件夹（db，disk）
</p>
<p style="line-height: 22.5px; white-space: normal;">
    ioType：声明是输入，还是输出参数（in，out）
</p>
<p style="line-height: 22.5px; white-space: normal;">
    Value： 指定默认值
</p>
<p style="line-height: 22.5px; white-space: normal;">
    注 意：param 取值有两种方式 ${@paramName} 和 #{@paramName}。前者为动
</p>
<p style="line-height: 22.5px; white-space: normal;">
    态设值，后者为静态设值。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    4.3 query标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;query name=&quot;load&quot; pagerSize=&quot;10&quot;&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：query 为 model 标签的子标签，在 model 中可以定义多个 query，用 name
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属性区分， 一个 model 下 面只能有一个默认的 query 对象， 及没有 name 属性。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属 性：name：唯一标示 model 中的多个 query 对象
</p>
<p style="line-height: 22.5px; white-space: normal;">
    pagerSize：设置分页大小
</p>
<p style="line-height: 22.5px; white-space: normal;">
    子标签：&lt;param&gt;、 &lt;sql&gt; 、&lt;filter&gt;
</p>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;sql&gt;
    select * from sys_user where user_id = ${@user_id}
&lt;/sql&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：sql 为 query 的子标签，用于定义 query 中对应的 sql 语句；
</p>
<p style="line-height: 22.5px; white-space: normal;">
    语句中可以用${@param 名}取定义的 param 参数。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    4.4 filter标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;filter name=&quot;user_id&quot; express=&quot;user_id = ${@user_id}&quot; &gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：sql 为 query 的子标签，用于定义 query 中对应的过滤条件
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属 性：name：作为唯一标示，当前台传过来的参数与 name 属性匹配时
</p>
<p style="line-height: 22.5px; white-space: normal;">
    过滤条件生效。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    Express：按照值进行过滤，express中可以遵循${@变量名}取值
</p>
<p style="line-height: 22.5px; white-space: normal;">
    声 明：express取值默认是从 parameter 里面取值，如果 param 没有，则
</p>
<p style="line-height: 22.5px; white-space: normal;">
    寻找 request，如果还是没有，选择 currentPath 里面的值。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    #WHERE_CLAUSE# 和 #ADN_CLAUSE# 为 express 的落脚处
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    4.5 execute标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;execute name=&quot;add&quot;&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：execute 为 model 标签的子标签，在 model 中可以定义多个 execute，
</p>
<p style="line-height: 22.5px; white-space: normal;">
    用 name 属性区分，一个 model 下 面只能有一个默认的 execute 对象，
</p>
<p style="line-height: 22.5px; white-space: normal;">
    及没有 name 属性。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属 性：name：唯一标示 model 中的多个 execute 对象
</p>
<p style="line-height: 22.5px; white-space: normal;">
    子标签：&lt;param&gt;、 &lt;sqls&gt;
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    4.6 sqls标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;sqls&gt;
    &lt;executeSql&gt;&lt;/executeSql&gt;
    ...子标签...
&lt;/sqls&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：sqls 为 execute 中需要执行的 sql 集合
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属 性：无
</p>
<p style="line-height: 22.5px; white-space: normal;">
    子标签：&lt;executeSql&gt;、&lt;batchSql&gt;、&lt;whenSql&gt;、&lt;querySql&gt;、&lt;collisionSql&gt;、
</p>
<p style="line-height: 22.5px; white-space: normal;">
    &lt;javaAction&gt;、&lt;execute&gt;、&lt;query&gt;（调用 model 中的 query对象）
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    4.7 executeSql标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;executeSql&gt;
    insert into sys_user(user_id)values(${@user_id})
&lt;/executeSql&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：executeSql 为 sqls 的子标签，用于定义 execute 执行对应的 sql 语句；
</p>
<p style="line-height: 22.5px; white-space: normal;">
    语句中可以用${@param 名}取定义的 param 参数。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属性：generatedKeyParam 自动生成主键 返回值放入对应的param，该param的ioType为out
</p>
<p style="line-height: 22.5px; white-space: normal;">
    &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;affectedCountParam 修改或删除记录对应的条数，放入对应的param，该param的ioType为out
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    4.8 batchSql 标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;batchSql cursor=&quot;select * from sys_user&quot;&gt;
    &lt;executeSql&gt;&lt;/executeSql&gt;
    ...子标签...
&lt;/batchSql&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：把 cursor 作为查询游标，查询出多行记录，然后循环的执行其子标签。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    语句中可以用${@param 名}取定义的 param 参数。查询出来的结果
</p>
<p style="line-height: 22.5px; white-space: normal;">
    将放入到 outParam 这个 map 中，参数 param 可以取到里面的值。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    子标签：&lt;executeSql&gt;、&lt;batchSql&gt;、&lt;whenSql&gt;、&lt;querySql&gt;、&lt;collisionSql&gt;、
</p>
<p style="line-height: 22.5px; white-space: normal;">
    &lt;javaAction&gt;、&lt;execute&gt;、&lt;query&gt;（调用 model 中的 query对象）
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    4.9 whenSql标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;whenSql when=&quot;${@user_id} = 1&quot;&gt;
    &lt;executeSql&gt;&lt;/executeSql&gt;
    ...子标签...
&lt;/whenSql&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：把 when 作为条件，当成立的时候执行其子标签。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    语句中可以用${@param 名}取定义的 param 参数。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    子标签：&lt;executeSql&gt;、&lt;batchSql&gt;、&lt;whenSql&gt;、&lt;querySql&gt;、&lt;collisionSql&gt;、
</p>
<p style="line-height: 22.5px; white-space: normal;">
    &lt;javaAction&gt;、&lt;execute&gt;、&lt;query&gt;（调用 model 中的 query对象）
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    4.10 querysql标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;querySql&gt;
    Select * from sys_user
&lt;/querySql&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：querySql 为 sqls 的子标签，用于定义 execute 执行对应的 sql 语句；
</p>
<p style="line-height: 22.5px; white-space: normal;">
    语句中可以用${@param 名}取定义的 param 参数。 查询出来的结果对对应参数
</p>
<p style="line-height: 22.5px; white-space: normal;">
    进行赋值操作。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    4.11 collisionSql标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;collisionSql where=&quot;${@user_id} = 1&quot; message=&quot;user_id 为 1 的数据已存在！&quot;&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：把 where 作为条件，当成立的时候抛出 message 定义的消息。
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属 性：where：碰撞条件
</p>
<p style="line-height: 22.5px; white-space: normal;">
    Message：抛出的错误消息
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h2>
    4.12 java 标签
</h2>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;java className=&quot;com.nfwork.test&quot; method=&quot;sayHello&quot;&gt;</pre>
<p></p>
<p style="line-height: 22.5px; white-space: normal;">
    描 述：调用 java 方法，对应的 class 要继承 ActionSupport 类。从来可以得到
</p>
<p style="line-height: 22.5px; white-space: normal;">
    pagerContext、params 等 dbound 内置对象
</p>
<p style="line-height: 22.5px; white-space: normal;">
    属 性：className：类名
</p>
<p style="line-height: 22.5px; white-space: normal;">
    method：方法名
</p>
<p style="line-height: 22.5px; white-space: normal;">
    <br/>
</p>
<h1>
    五、文件上传与下载
</h1>
<h2>
    5.1、DBFound文件上传
</h2>
<p>
    1、首先定义一个 form，代码如下
</p>
<pre class="brush:html;toolbar: true; auto-links: false;">&lt;d:form id=&quot;uploadform&quot; width=&quot;400&quot; labelWidth=&quot;70&quot; fileUpload=&quot;true&quot; &gt;
    &lt;d:line columnWidth=&quot;1&quot;&gt;
        &lt;d:field name=&quot;file&quot; id=&quot;file_cmp&quot; required=&quot;true&quot; prompt=&quot;附 件&quot; editor=&quot;file&quot;/&gt;
    &lt;/d:line&gt;
&lt;/d:form&gt;</pre>
<p></p>
<p>
    2、调用下面 JavaScript 进行 form 提交，代码如下
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">uploadform.form.submit({
    url:&#39;upload.execute!add?pk_value=${param.pk_value}
    &amp;table_name=${param.table_name}&#39;,
    method:&#39;post&#39;
});</pre>
<p></p>
<p>
    3 、服务器端 model 写法，代码如下
</p>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;execute name=&quot;add&quot;&gt;
    &lt;param name=&quot;file_id&quot; UUID=&quot;true&quot; /&gt;
    &lt;param name=&quot;file_name&quot; dataType=&quot;varchar&quot; /&gt;
    &lt;param name=&quot;file_type&quot; dataType=&quot;varchar&quot; /&gt;
    &lt;param name=&quot;file_size&quot; dataType=&quot;number&quot; /&gt;
    &lt;param name=&quot;file&quot; dataType=&quot;file&quot; /&gt;
    &lt;sqls&gt;
        &lt;executeSql&gt;
            &lt;![CDATA[
            insert into sys_upload_file
                (file_id,
                file_name,
                file_content,
                file_type,
                file_size,
                table_name,
                pk_value)
            values (${@file_id},
                    ${@file_name},
                    ${@file},
                    ${@file_type},
                    ${@file_size},
                    ${@table_name},
                    ${@pk_value})
             ]]&gt;
        &lt;/executeSql&gt;
    &lt;/sqls&gt;
&lt;/execute&gt;</pre>
<p></p>
<p>
    这样就轻松的实现了 将文件上传到数据库。同时 dbfound 支持上传文档到文件夹。只需要设置 param 的
</p>
<p>
    fileSaveType 属性（db 保存到数据库、disk 保存到文件夹，默认 db） 。
</p>
<p>
    _name, _size , _type 根据上传的文件的param，dbfound自动分析得到。 如果上传的param的name为file。
</p>
<p>
    所以我们就可以根据 file_name, file_type, file_size 得到对应属性。
</p>
<p>
    当 file 保存到文件夹时参数 file 的 value 为对应硬盘上保存的文件名称。
</p>
<p>
    <br/>
</p>
<h2>
    5.2 、DBFound 文件下载
</h2>
<p>
    dbfound 文件下载支持从数据库下载 和 从文件系统下载两种方式。
</p>
<p>
    根据 fileSaveType 区分，如果是 db 就从数据库取，如果是 disk 就从文件系统取。默认为 db。
</p>
<p>
    下面为从数据库取文件的 execute 例子
</p>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;execute&gt;
    &lt;param name=&quot;file_id&quot; dataType=&quot;varchar&quot; /&gt;
    &lt;param name=&quot;file_name&quot; dataType=&quot;varchar&quot; /&gt;
    &lt;param name=&quot;content&quot; dataType=&quot;file&quot; ioType=&quot;out&quot; fileNameParam=&quot;file_name&quot; /&gt;
    &lt;sqls&gt;
        &lt;querySql&gt;
            &lt;![CDATA[
            SELECT f.file_name , f.file_content content
              FROM sams.sys_upload_file f
             WHERE f.file_id = ${@file_id}
            ]]&gt;
        &lt;/querySql&gt;
    &lt;/sqls&gt;
&lt;/execute&gt;</pre>
<p></p>
<p>
    下面为从文件系统取的例子
</p>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;execute name=&quot;diskdown&quot;&gt;
    &lt;param name=&quot;file_name&quot; dataType=&quot;varchar&quot; /&gt;
    &lt;param name=&quot;content&quot; dataType=&quot;file&quot; ioType=&quot;out&quot; fileSaveType=&quot;disk&quot; fileNameParam=&quot;file_name&quot; /&gt;
    &lt;sqls&gt;
        &lt;querySql&gt;
            &lt;![CDATA[
            select &#39;应用服务器安装报告.doc&#39; file_name,
                    &#39;AQEYDSHID.doc&#39; content
            from dual
            ]]&gt;
    &lt;/querySql&gt;
    &lt;/sqls&gt;
&lt;/execute&gt;</pre>
<p></p>
<p>
    <br/>
</p>
<p>
    参数 content 说明文件夹下 这个文件叫什么名字，参数 file_name 说明下载文件实际的名字。通过设置
</p>
<p>
    fileNameParam属性来实现绑定。
</p>
<p>
    如果在知道文件名字的前提下 dbdound 提供了更简单的下载方式，代码如下
</p>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;execute name=&quot;download&quot;&gt;
    &lt;param name=&quot;file_name&quot; dataType=&quot;varchar&quot; value=&quot;应用服务器安装报告.doc&quot; /&gt;
    &lt;param name=&quot;content&quot; dataType=&quot;file&quot; ioType=&quot;out&quot; fileSaveType=&quot;disk&quot; value=&quot;AQEYDSHID.doc&quot;
fileNameParam=&quot;file_name&quot; /&gt;
&lt;/execute&gt;</pre>
<p></p>
<p>
    这样我们就实现了轻松下载。 我们根据参数content的value可以就到对应的文件， 然后根据fileNameParam
</p>
<p>
    找到最终的文件名称，从而进行下载。
</p>
<p>
    写好了 model 文件，我们就可以反问 url 进行下载了
</p>
<p>
    通过访问：http://localhost:8080/dbfound/download.execute!download
</p>
<p>
    我们通过名为 download 的 execute 就得到了应用服务器安装报告.doc 这个文件。
</p>
<p>
    <br/>
</p>
<p>
    <br/>
</p>
<h1>
    六、excel导入与导出
</h1>
<h2>
    6.1、excel导入
</h2>
<p>
    A、定义 form：
</p>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:form id=&quot;uploadform&quot; width=&quot;400&quot; labelWidth=&quot;70&quot; fileUpload=&quot;true&quot; &gt;
    &lt;d:line columnWidth=&quot;1&quot;&gt;
        &lt;d:field name=&quot;file&quot; width=&quot;280&quot; required=&quot;true&quot; prompt=&quot;excel文件&quot; editor=&quot;file&quot;/&gt;
    &lt;/d:line&gt;
&lt;/d:form&gt;</pre>
<p></p>
<p>
    B、提交 js 函数与文件上传一致。
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">uploadform.form.submit({
    url:&#39;upload.execute!batch_add&#39;,
    method:&#39;post&#39;
});</pre>
<p></p>
<p>
    C、后台 model 写法： excelReader 将 excel 内容转化为 list&lt;map&gt;
</p>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;execute name=&quot;batch_add&quot;&gt;
    &lt;param name=&quot;发货单号&quot; dataType=&quot;varchar&quot; /&gt;
    &lt;param name=&quot;单据日期&quot; dataType=&quot;varchar&quot; /&gt;
    &lt;param name=&quot;收发类别&quot; dataType=&quot;number&quot; /&gt;
    &lt;param name=&quot;客户编码&quot; dataType=&quot;varchar&quot; /&gt;
    &lt;param name=&quot;部门编码&quot; dataType=&quot;varchar&quot; /&gt;
    &lt;param name=&quot;file_name&quot; dataType=&quot;varchar&quot; /&gt;
    &lt;param name=&quot;file&quot; dataType=&quot;file&quot; /&gt;
    &lt;sqls&gt;
        &lt;excelReader sourceParam=&quot;file&quot; rootPath=&quot;exceldatas&quot;/&gt;
        &lt;batchSql sourcePath=&quot;exceldatas[0]&quot;&gt;
        &lt;executeSql&gt;
            &lt;![CDATA[
                insert into shipments_document(
                        shipments_code,
                        document_time,
                        take_type ,
                        customer_code,
                        unit_code)
                values(${@发货单号},
                        ${@单据日期},
                        ${@收发类别},
                        ${@客户编码},
                        ${@部门编码})
                ]]&gt;
            &lt;/executeSql&gt;
        &lt;/batchSql&gt;
    &lt;/sqls&gt;
&lt;/execute&gt;</pre>
<p></p>
<h2>
    6.2、excel导出
</h2>
<p>
    dbfound excel 导出，只需要在 grid 定义 gridButton 声明 type = ‘excel’；
</p>
<pre class="brush:xml;toolbar: true; auto-links: false;">&lt;d:grid id=&quot;itemGrid&quot; queryUrl=&quot;report/buyItems.query!count_query&quot; &gt;
    &lt;d:toolBar&gt;
        &lt;d:gridButton type=&quot;excel&quot; /&gt;
    &lt;/d:toolBar&gt;
    &lt;d:columns&gt;
        &lt;d:column name=&quot;item_code&quot; width=&quot;110&quot; prompt=&quot;产品编号&quot; /&gt;
        &lt;d:column name=&quot;item_name&quot; width=&quot;360&quot; prompt=&quot;产品名称&quot; /&gt;
        &lt;d:column name=&quot;purchase_number&quot; prompt=&quot;数量&quot; width=&quot;80&quot; /&gt;
        &lt;d:column name=&quot;sigle_price&quot; prompt=&quot;含税单价&quot; width=&quot;100&quot; /&gt;
        &lt;d:column name=&quot;total_price&quot; width=&quot;100&quot; prompt=&quot;含税金额&quot; /&gt;
    &lt;/d:columns&gt;
&lt;/d:grid&gt;</pre>
<p></p>
<p>
    <br/>
</p>
<h1>
    七、数据交互与存储
</h1>
<p>
    dbfound 前后台以 json 格式数据进行交互。前台传过来的数据，后台转化为一个 List&lt;Map&gt;的
</p>
<p>
    数据树结构。
</p>
<p>
    dbfound 的数据存储 分为四大区域
</p>
<p>
    1、param （对应前台传过来的参数） 。
</p>
<p>
    2、request （对应 http request 中设置的属性） 。
</p>
<p>
    3、session （对应 http session 中设置的属性） 。
</p>
<p>
    4、outParam （对应 dbfound Model中的 out 参数，将其返回到客户端） 。
</p>
<p>
    案例说明：
</p>
<p>
    一、在jsp页面中我们用$D.request 来请求服务器地址。传递了user 和 role两个对象
</p>
<p>
    到服务器端。
</p>
<pre class="brush:js;toolbar: true; auto-links: false;">function test() {
    var param = {};
    param.user = {code:&quot;10000&quot;,name:&quot;黄炯&quot;};
    param.role = {code:&quot;ADMIN&quot;,name:&quot;管理员&quot;}
    $D.request(&quot;sys/user.do!test&quot;,param,function(resObj){
        $D.showMessage(resObj.message);
    });
}</pre>
<p></p>
<p>
    DBFound 框架（暖枫工作室）
</p>
<p>
    26
</p>
<p>
    二、在服务器端，我们在thread中可以得到传输过来的数据。
</p>
<pre class="brush:java;toolbar: true; auto-links: false;">public ResponseObject test(Context context) throws Exception {
    LogUtil.info(&quot;path /: &quot;+context.getDatas());
    LogUtil.info(&quot;path /param: &quot;+context.getData(&quot;param&quot;));
    LogUtil.info(&quot;path /param/user: &quot;+context.getData(&quot;param.user&quot;));
    LogUtil.info(&quot;path /param/user/name: &quot;+context.getData(&quot;param.user.name&quot;));
    ResponseObject ro = new ResponseObject();
    ro.setMessage(&quot;测试成功啦！ ！&quot;);
    ro.setSuccess(true);
    return ro;
}</pre>
<p></p>
<p>
    打印出来的数据：
</p>
<pre class="brush:sql;toolbar: true; auto-links: false;">2013-06-02 16:16:41,270 INFO [dbfound] - path /:{session={role_id=3, user_code=admin, user_id=2},param={role={name=管理员, code=ADMIN}, user={name=黄炯, code=10000}}}
2013-06-02 16:16:41,270 INFO [dbfound] - path /param:{role={name=管理员, code=ADMIN}, user={name=黄炯, code=10000}}
2013-06-02 16:16:41,270 INFO [dbfound] - path /param/user:{name=黄炯, code=10000}
2013-06-02 16:16:41,270 INFO [dbfound] - path /param/user/name:黄炯</pre>
<p></p>
<p>
    三、在服务器端 new 一个ResponseObject 对象返回到客户端。客户端接收到服
</p>
<p>
    务器端的反馈消息。
</p>
<p>
    <br/>
</p>