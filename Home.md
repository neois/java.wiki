<div id="post-view100033221834" class="post-view pcol2 _param(1) _postViewArea100033221834">
							<p>.NET으로 생성한 Web Service를 Java의 Web Service Client를 생성해 호출하는 방법에 대해서 예제를 통해서 살펴보자.</p>
<p>.NET은 Web Service를&nbsp;초기부터&nbsp;지원하고 있으며 3.0에서는 WCF를 통해 좀더 SOA 모델에 가까운 서비스를 지원하고 있다.</p>
<p>Java에서는 기존에는 JAX-RPC를 통해 지원하던 Web Service를 Java EE 5&nbsp;에서는 JAX-WS (Java API for XML Web Services)를 통해 지원하고 있다.&nbsp;</p>
<p>여기서는 .NET의 Web Service와 Apache의 Web Service 프로젝트인 AXIS를&nbsp;사용하여 테스트하도록 하겠다.</p>
<p>&nbsp;</p>
<p>1. visual studio를 이용해&nbsp;.NET Web Service를 생성하도록 한다.</p>
<p>New&nbsp;Web Site를 추가한 후 ASP.NET Web Service를 선택한다. </p>
<p>Service.asmx 파일을 열어 아래와 같이 간단한 Web Method를 추가한다.</p>
<p>&nbsp;</p>
<p><font style="BACKGROUND-COLOR: #e4e4e4">[WebMethod]<br>public string CallService (string name)<br>{<br>&nbsp;&nbsp;&nbsp; return "result name : " + name;<br>}<br></font></p>
<p>&nbsp;</p>
<p>2. <a target="_blank" class="con_link" href="http://www.eclipse.org/webtools/">eclipse WTP(Web Tools&nbsp;Platform)</a>을 이용해 Web Service client를 개발하도록 하자.</p>
<p>(eclipse WTP를 설정하는 방법은 별도의 문서를 참고하도록 한다.)</p>
<p>eclipse에서 Java 프로젝트를 생성한 후 프로젝트 속성의 Java Build Path 에서 AXIS 관련 Lib를 설정해 준다.</p>
<center><img src="http://postfiles1.naver.net/data25/2007/1/24/240/axis-dworyu.jpg?type=w3" width="511" height="285" style="cursor: pointer;" id="data25/2007/1/24/240/axis-dworyu.jpg" onclick="popview(this, '90000003_00000000000000174A71D4CA')" alt="" class="_photoImage" data-lazy-src=""></center>
<p>&nbsp;</p>
<p>프로젝트에서 New를 선택한 후 Web Services의 Web Service Client를 생성한다.</p>
<p>WSDL값은 1에서 생성한 .NET Web Service의 WSDL을 입력한다. </p>
<p>(예, <a target="_blank" class="con_link" href="http://localhost:3961/SampleService/Service.asmx?wsdl">http://localhost:3961/SampleService/Service.asmx?wsdl</a>&nbsp;)</p>
<p>생성을 하게 되면 자동으로 Web Service Client가 생성이 된다.</p>
<p>&nbsp;</p>
<p>3. 생성된 Web Service Client를 사용하기 Java Application을 작성해 보자.</p>
<p>아래와 같이 간단하게 작성해 테스트 해보면 되겠다.</p>
<p><font style="BACKGROUND-COLOR: #e4e4e4">public static void main(String[] args) throws Exception{<br>&nbsp;&nbsp;ServiceSoapProxy proxy = new ServiceSoapProxy();<br>&nbsp;&nbsp;System.out.println(proxy.callService("ryu"));<br></font></p>
<p><font style="BACKGROUND-COLOR: #e4e4e4">}</font></p>
<p><font style="BACKGROUND-COLOR: #e4e4e4"></font>&nbsp;</p>
<p>이 예제에서는 자동으로 생성된 파일을 이용하였으나 동적으로 Web Service를 호출해야 하는 경우에는 아래 첨부 파일 (ServiceProxy)을 사용하여 아래와 같이 호출하면 되겠다.</p>
<p>(단, input/output 파라미터는 모두 string으로&nbsp;정의되었다고 가정한다.)</p>
<p><font style="BACKGROUND-COLOR: #e4e4e4">public static void main(String[] args) {</font><br></p>
<p><font style="BACKGROUND-COLOR: #e4e4e4">HashMap map = new HashMap();<br>map.put("name", "류대원 ");&nbsp;<br>try {<br>&nbsp;&nbsp;&nbsp;String ret = (String) ServiceProxy.CallService("</font><a target="_blank" class="con_link" href="http://localhost:3961/SampleService/Service.asmx"><font style="BACKGROUND-COLOR: #e4e4e4">http://localhost:3961/SampleService/Service.asmx</font></a><font style="BACKGROUND-COLOR: #e4e4e4">", "</font><a target="_blank" class="con_link" href="http://tempuri.org/&quot;,&quot;CallService"><font style="BACKGROUND-COLOR: #e4e4e4">http://tempuri.org/","CallService</font></a><font style="BACKGROUND-COLOR: #e4e4e4">", map );<br>&nbsp;&nbsp;&nbsp;System.out.println("Test1 : " + ret);<br>} catch (Exception e) {<br>&nbsp;&nbsp;&nbsp;e.printStackTrace();<br>}</font></p>
<p><font style="BACKGROUND-COLOR: #e4e4e4">}</font></p>
<p><font style="BACKGROUND-COLOR: #e4e4e4"></font>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
						</div>
