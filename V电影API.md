##声明
以下所有 API 均由**V电影**(http://www.vmovier.com/ )提供，本人(Mao Qi)采取非正常手段获取。获取与共享之行为或有侵犯V电影权益的嫌疑。若被告知需停止共享与使用，本人会及时删除此页面与整个项目。<br />请您暸解相关情况，并遵守相关协议。

##API说明
- 接受格式为JSON
- HTTP Method为`GET`和`POST`,下面会注明

##API分析
###1.首页`最新`Banner
- `GET` URL:`https://app.vmovier.com/apiv3/index/getBanner`
- 相应实例
 
		data: [
			{
				image: "http://cs.vmoiver.com/Uploads/Banner/2017/03/09/58c13357c5569.jpg",
				extra_data: {
					app_banner_type: "1",
					app_banner_param: "http://www.vmovier.com/fan206?inner_app=1",
					app_show_type: ""
				}
			}
	  	]
			
- 分析：
	- `image`：显示的图片
	- `extra_data`
		- `app_banner_type`：有两个参数`1`和`2`，`1`代表打开是网页，`2`代表打开是视频页
		- `app_banner_param`：和`app_banner_type`配合使用，若`app_banner_type`为1，则这里是网址链接；若`app_banner_type`为2，则这里是视频id，后面`POST`请求视频链接会用到

###2.首页`最新`List
- `GET＆POST` URL:`https://app.vmovier.com/apiv3/post/getPostByTab`
	- `说明`：第一次获取List时用`GET`请求，服务器会返回10条item，之后再加载则用`POST`请求
		- `POST`参数：
			- `Header`：`Content-Type: application/x-www-form-urlencoded`
			- `Body`：`p=2&size=20&tab=latest`
				- `p`：请求的第几段数据，第一次`POST`则为2，依次递增。
				- 其他参数都不变
- 相应实例：

		data: [
			{
				postid: "51307",
				title: "《速度与激情8》最新预告，汽车狂流汹涌！",
				wx_small_app_title: "「速度与激情8」最新预告 汽车狂流汹涌",
				pid: "1",
				app_fu_title: "",
				is_xpc: "0",
				is_promote: "0",
				is_xpc_zp: "0",
				is_xpc_cp: "0",
				is_xpc_fx: "0",
				is_album: "0",
				tags: "",
				recent_hot: "0",
				discussion: "0",
				image: "http://cs.vmoiver.com/Uploads/cover/2017-03-10/58c215fd8d845_cut.jpeg",
				rating: "7.5",
				duration: "194",
				publish_time: "1489114800",
				like_num: "63",
				share_num: "209",
				cates: [
						{
							cateid: "43",
							catename: "预告"
						}
					],
				request_url: "http://app.vmoiver.com/51307?qingapp=app_new"
			}
		]

- 分析：
	- `postid`：`POST`请求视频链接时会用到的参数
	- `wx_small_app_title`：显示的标题
	- `image`：显示图片的url
	- `duration`：视频时长
	- `publish_time`：发表的时间
	- `cates`：
		- `catename`：分类名称

###3.首页`频道`List
- `GET` URL：`https://app.vmovier.com/apiv3/cate/getList`
- 相应实例：

		data: [
			{
				cate_type: "0",
				orderid: "1",
				cateid: "6",
				catename: "创意",
				alias: "Idea",
				icon: "http://cs.vmoiver.com/Uploads/Series/2016-04-12/570c9f3d1bc2d.jpg"
			}
		]
- 分析：
	- `catename`：频道名称
	- `icon`：显示的图片

