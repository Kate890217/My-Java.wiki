根据pageSize和pageCount从20个数据中，按照pageSize的顺序相应的数据，返回到前面，进行拼接，实现html的展现。
前端展示：
$.ajax({
                    type:'GET',
                    dataType:"json",    //返回的数据类型应该为json对象
                    url:"tuijian/reset?docid="+docid+"&pid="+pid+"&cid="+cid+"&gp="+encodeURIComponent(gp)+"&pageNum="+pageNum+"&pageSize="+pageSize,    //请求的action的地址，并且传入相应的参数
                    success:function(data){
                        var _html = "";
                        for(var i = 0; i < data.data.length; i++){
                        	var item = data.data[i];
                        	_html += "<td><a href='apkdetail?w=1528&pid="+item.pid+"&cid="+item.cid+"&docid="+item.docid+"&"+gp+"'><img src='"+item.icon_url+"' width='57px' height='57px'><span>"+item.apkname+"</span><em>";
                        	for (var j = 0; j < 5; j++) {
                				if (j < item.star) {
                					_html+="<img src='/staticapp/images/star1.gif'/>";
                				} else {
                					_html+="<img src='/staticapp/images/star2.gif'/>";
                				}
                			}
                        	_html+="</em></a></td>";
                        }
                        $("#op-hobby").html(_html);
                        var pageCount = 1;
                        if(data!='' && data.pageCount!='' && data.pageCount!=undefined){
                           pageCount=data.pageCount;
                        }
                    	pageNum++;
                        pageNum = pageNum > pageCount ? pageNum%pageCount : pageNum;
                    }
                });



Action：
@RequestMapping({ "/tuijian/reset" })
	@ResponseBody
	public void reset(HttpServletRequest req, HttpServletResponse resp) {
    	Pair<String, List<QueryItem>> pair = FindApkFilter.executeNewReset(req);
        int pageSize = ServletRequestUtils.getIntParameter(req,"pageSize",4);
    	com.alibaba.fastjson.JSONArray array=new com.alibaba.fastjson.JSONArray();  
		List<QueryItem> items = pair.getRight();
        int pageCount=1;
        if(_.isNotEmpty(pair.getLeft())){
            pageCount = (Integer.valueOf(pair.getLeft())-1)/pageSize+1;
        }
        JSONObject json = new JSONObject();
		for(QueryItem item : items){
			JSONObject o = new JSONObject();
			o.put("apkname", QueryItemMethod.uiName(item.getName(), 5, 8));
			o.put("star", QueryItemMethod.getStar(item));
			o.put("icon_url", QueryItemMethod.getImage(item.getLogo_url(), "76", null, true));
			o.put("docid", item.getDocid());
			o.put("cid", item.getCid());
			o.put("pid", item.getPid());
			array.add(o);
		}
        json.put("data",array);
        json.put("pageCount",pageCount);
		try {
            writeJson(json.toJSONString(),resp);
        } catch (Exception e) {
            logger.error("reset",e);
        }
    	
    }


Service：
public static Pair<String, List<QueryItem>> executeNewReset(HttpServletRequest req) {
		String docid = getDocid(req);
		String pid = req.getParameter("pid");
		String cid = req.getParameter("cid");
		int pageNum = ServletRequestUtils.getIntParameter(req, "pageNum",1);
		int pageSize = ServletRequestUtils.getIntParameter(req, "pageSize",4);
		pid = pid == null ? "34" : pid;
		cid = cid == null ? (pid.equals("34") ? "49" : "31") : cid;
		String params = String.format("?docid=%s&pid=%s&cid=%s&psize=%s", docid, pid, cid, psize);

		if (servers == null || servers.length <= 0) {
			return null;
		}
		int selected = r.nextInt(servers.length);
		String memkey = servers[selected] + params;
		WapHttpClient client = new WapHttpClient(memkey);
		String json = client.getContent("UTF-8");
		JSONObject o = (JSONObject) JSONValue.parse(json);
		JSONArray arr = (JSONArray) o.get("recommendation");
		List<String> docidlist = new ArrayList<String>(arr.size());
		for (int i = 0; i < arr.size(); i++) {
			JSONObject key = (JSONObject) arr.get(i);
			docidlist.add(String.valueOf(key.get("key")));
		}
		return Pair.of(_.toStr(arr.size()), getFourItems(docidlist, docid, pageNum, pageSize)) ;
	}


Service1：
private static List<QueryItem> getFourItems(List<String> items, String docid, int pageNum, int pageSize) {
		List<String> temp = new ArrayList<String>();
		List<QueryItem> resultList = new ArrayList<QueryItem>();
		if (items != null) {
			for (int i = 0; i < items.size(); i++) {
				if (items.get(i).equals(docid)) {
					items.remove(i--);
				}
			}			
			if(pageNum<1){
				pageNum = 1;
			}
			if(pageSize<1){
				pageSize = 1;
			}
			for(int i = (pageNum-1)*pageSize; i <= pageNum*pageSize-1; i++){
				temp.add(items.get(i));
			}
		}
		for(String strDocid : temp){
			QueryItem obj = RemoteAddr.byDocid(strDocid,false);
			if(obj!=null){
				resultList.add(obj);
			}	
		}
		return resultList;
	}