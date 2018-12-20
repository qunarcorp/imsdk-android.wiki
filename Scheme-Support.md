<table class="relative-table">
  <colgroup>
    <col/>
    <col/>
    <col/>
  </colgroup>
  <tbody>
    <tr>
      <th>功能</th>
      <th>uri</th>
      <th>说明</th>
    </tr>
    <tr>
      <td>唤起qtalk应用(启动app)</td>
      <td>
        <pre>qtalkaphone://start_qtalk_activity</pre>
      </td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <td>ops搜索</td>
      <td>
        <pre>qtalkaphone://rnsearch</pre>
      </td>
      <td>可搜索联系人、群组、聊天（RN页面）</td>
    </tr>
    <tr>
      <td>首页消息tab</td>
      <td>
        <pre>qtalkaphone://router/openHome?tab=message </pre>
      </td>
      <td>native消息页</td>
    </tr>
    <tr>
      <td colspan="1">首页通讯录tab</td>
      <td colspan="1">
        <pre>qtalkaphone://router/openHome?tab=contact</pre>
      </td>
      <td colspan="1">contact RN页</td>
    </tr>
    <tr>
      <td colspan="1">首页发现tab</td>
      <td colspan="1">
        <pre>qtalkaphone://router/openHome?tab=discovery</pre>
      </td>
      <td colspan="1">发现页 RN</td>
    </tr>
    <tr>
      <td colspan="1">首页我的tab</td>
      <td colspan="1">
        <pre>qtalkaphone://router/openHome?tab=mine</pre>
      </td>
      <td colspan="1">Mine RN</td>
    </tr>
    <tr>
      <td colspan="1">打开群会话</td>
      <td colspan="1">
        <pre>qtalkaphone://qunarchat/openGroupChat?jid=xxx</pre>
      </td>
      <td colspan="1">jid为群id</td>
    </tr>
    <tr>
      <td colspan="1">打开单人会话</td>
      <td colspan="1">
        <pre>qtalkaphone://qunarchat/openSingleChat?jid=xxx&amp;realJid=xxx</pre>
      </td>
      <td colspan="1">jid用户userid、jid为真实id（consult专用）</td>
    </tr>
    <tr>
      <td colspan="1">打开群会话详情</td>
      <td colspan="1">
        <pre>qtalkaphone://qunarchat/openGroupChatInfo?groupId=xxx</pre>
      </td>
      <td colspan="1">RN页面，groupId为群id</td>
    </tr>
    <tr>
      <td colspan="1">打开单人会话详情</td>
      <td colspan="1">
        <pre>qtalkaphone://qunarchat/openSingleChatInfo?userId=xxx&amp;realJid=xxx</pre>
      </td>
      <td colspan="1">RN页面，userId用户ID、realJid真实id(consult专用)</td>
    </tr>
    <tr>
      <td colspan="1">打开单人名片</td>
      <td colspan="1">
        <pre>qtalkaphone://qunarchat/openUserCard?jid=xxx</pre>
      </td>
      <td colspan="1">jid用户id</td>
    </tr>
    <tr>
      <td colspan="1">我的红包</td>
      <td colspan="1">
        <pre>qtalkaphone://qunarchat/hongbao</pre>
      </td>
      <td colspan="1">H5</td>
    </tr>
    <tr>
      <td colspan="1">我的账户余额</td>
      <td colspan="1">
        <pre>qtalkaphone://qunarchat/hongbao_balance</pre>
      </td>
      <td colspan="1">
        <p>H5</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">个人账户信息</td>
      <td colspan="1">
        <pre>qtalkaphone://qunarchat/account_info</pre>
      </td>
      <td colspan="1">RN页面</td>
    </tr>
    <tr>
      <td colspan="1">打开未读消息页面</td>
      <td colspan="1">
        <pre>qtalkaphone://qunarchat/unreadList</pre>
      </td>
      <td colspan="1">native页面</td>
    </tr>
    <tr>
      <td colspan="1">我的公众号</td>
      <td colspan="1">
        <pre>qtalkaphone://qunarchat/publicNumber</pre>
      </td>
      <td colspan="1">native页面</td>
    </tr>
    <tr>
      <td colspan="1">组织架构</td>
      <td colspan="1">
        <pre>qtalkaphone://qunarchat/openOrganizational</pre>
      </td>
      <td colspan="1">native页面</td>
    </tr>
    <tr>
      <td colspan="1">我的文件</td>
      <td colspan="1">
        <pre>qtalkaphone://qunarchat/myfile</pre>
      </td>
      <td colspan="1">native页面</td>
    </tr>
    <tr>
      <td colspan="1">创建群组</td>
      <td colspan="1">
        <pre>qtalkaphone://rnservice?module=GroupCard&amp;Screen=GroupMemberAdd</pre>
      </td>
      <td colspan="1">RN页面</td>
    </tr>
    <tr>
      <td colspan="1">我的群组</td>
      <td colspan="1">
        <pre>qtalkaphone://rnservice?module=Contacts&amp;Screen=GroupList</pre>
      </td>
      <td colspan="1">RN页面</td>
    </tr>
    <tr>
      <td colspan="1">扫一扫</td>
      <td colspan="1">
        <pre>qtalkaphone://qrcode</pre>
      </td>
      <td colspan="1">native页面</td>
    </tr>
    <tr>
      <td colspan="1">退出登录</td>
      <td colspan="1">
        <pre>qtalkaphone://logout</pre>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">切换账号</td>
      <td colspan="1">
        <pre>qtalkaphone://accountSwitch</pre>
      </td>
      <td colspan="1">native页面</td>
    </tr>
  </tbody>
</table>
