2014/12/15
缩略图的显示
private String resetIcon(String json){
        if(_.isNotEmpty(json)){
        	JSONObject resetJson = JSON.parseObject(json);
            String url = resetJson.getString("icon_url");
            resetJson.put("icon_url",TaglibUtil.thumb("S",url,null,true));
            return resetJson.toJSONString();
        }else{
        	return "";	
        }   	       
    }
    
    private String resetIcon(String json,String key){
    	if(_.isNotEmpty(json)&&_.isNotEmpty(key)){
	        JSONObject resetJson = JSON.parseObject(json);
	        JSONArray jsonArray = resetJson.getJSONArray(key);
	        for(int i = 0; i < jsonArray.size(); i++) {
	            JSONObject apklistJsonObject = jsonArray.getJSONObject(i);
	            String url = apklistJsonObject.getString("icon_url");
	            apklistJsonObject.put("icon_url", TaglibUtil.thumb("S",url,null,true));
	        }
        	return resetJson.toJSONString();
    	}else{
    		return "";
    	}
    }
调用者两个函数，实现icon_url字段的包装