Welcome to the View-Page wiki!
This project is realize some invironment:
1. jquery.js
2. vue.js
You can use for this examples:
First,you need to call the method: 
## ## mPage.pageTpl(count, pageSize, pageIndex, showSize, params);
it means //count数据记录总条数, pageSize每页显示条数 默认10条, p当前页, showSize每页显示的页数, params上传参数
Secondly,you need to callback the click events to get the paging data.
## // jump跳转的页码  params参数
## function getPageData(jump, params) {
##     vm.queryTaskList(params.taskType, jump);
## }