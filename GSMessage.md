GS messages are sent over [SRP segments](SRP).

## Header
```cpp
struct GSMessageHeader {
  unsigned short type;
}
```

### Type
The value `0xDB00` indicates encryption.

```cpp
void __fastcall clGSMessage::DebugMessageType(clGSMessage *this, unsigned __int8 type, char *a3)
{
  switch ( type )
  {
    case 1u:
      strcpy(a3, "NEWUSERREQUEST");
      break;
    case 2u:
      strcpy(a3, "CONNECTIONREQUEST");
      break;
    case 3u:
      strcpy(a3, "PLAYERNEW");
      break;
    case 4u:
      strcpy(a3, "DISCONNECTION");
      break;
    case 5u:
      strcpy(a3, "PLAYERREMOVED");
      break;
    case 7u:
      strcpy(a3, "NEWS");
      break;
    case 8u:
      strcpy(a3, "SEARCHPLAYER");
      break;
    case 9u:
      strcpy(a3, "REMOVEACCOUNT");
      break;
    case 0xBu:
      strcpy(a3, "SERVERSLIST");
      break;
    case 0xDu:
      strcpy(a3, "SESSIONLIST");
      break;
    case 0xFu:
      strcpy(a3, "PLAYERLIST");
      break;
    case 0x10u:
      strcpy(a3, "GETGROUPINFO");
      break;
    case 0x11u:
      strcpy(a3, "GROUPINFO");
      break;
    case 0x12u:
      strcpy(a3, "GETPLAYERINFO");
      break;
    case 0x13u:
      strcpy(a3, "PLAYERINFO");
      break;
    case 0x14u:
      strcpy(a3, "CHATALL");
      break;
    case 0x15u:
      strcpy(a3, "CHATLIST");
      break;
    case 0x16u:
      strcpy(a3, "CHATSESSION");
      break;
    case 0x18u:
      strcpy(a3, "CHAT");
      break;
    case 0x1Au:
      strcpy(a3, "CREATESESSION");
      break;
    case 0x1Bu:
      strcpy(a3, "SESSIONNEW");
      break;
    case 0x1Cu:
      strcpy(a3, "JOINSESSION");
      break;
    case 0x1Fu:
      strcpy(a3, "JOINNEW");
      break;
    case 0x20u:
      strcpy(a3, "LEAVESESSION");
      break;
    case 0x21u:
      strcpy(a3, "JOINLEAVE");
      break;
    case 0x22u:
      strcpy(a3, "SESSIONREMOVE");
      break;
    case 0x26u:
      strcpy(a3, "GSSUCCESS");
      break;
    case 0x27u:
      strcpy(a3, "GSFAIL");
      break;
    case 0x28u:
      strcpy(a3, "BEGINGAME");
      break;
    case 0x2Du:
      strcpy(a3, "UPDATEPLAYERINFO");
      break;
    case 0x30u:
      strcpy(a3, "MASTERCHANGED");
      break;
    case 0x33u:
      strcpy(a3, "UPDATESESSIONSTATE");
      break;
    case 0x34u:
      strcpy(a3, "URGENTMESSAGE");
      break;
    case 0x36u:
      strcpy(a3, "NEWWAITMODULE");
      break;
    case 0x37u:
      strcpy(a3, "KILLMODULE");
      break;
    case 0x3Au:
      strcpy(a3, "STILLALIVE");
      break;
    case 0x3Bu:
      strcpy(a3, "PING");
      break;
    case 0x3Cu:
      strcpy(a3, "PLAYERKICK");
      break;
    case 0x3Du:
      strcpy(a3, "PLAYERMUTE");
      break;
    case 0x3Eu:
      strcpy(a3, "ALLOWGAME");
      break;
    case 0x3Fu:
      strcpy(a3, "FORBIDGAME");
      break;
    case 0x40u:
      strcpy(a3, "GAMELIST");
      break;
    case 0x41u:
      strcpy(a3, "UPDATEADVERTISMEMENTS");
      break;
    case 0x42u:
      strcpy(a3, "UPDATENEWS");
      break;
    case 0x43u:
      strcpy(a3, "VERSIONLIST");
      break;
    case 0x44u:
      strcpy(a3, "UPDATEVERSIONS");
      break;
    case 0x46u:
      strcpy(a3, "UPDATEDISTANTROUTERS");
      break;
    case 0x47u:
      strcpy(a3, "ADMINLOGIN");
      break;
    case 0x48u:
      strcpy(a3, "STAT_PLAYER");
      break;
    case 0x49u:
      strcpy(a3, "STAT_GAME");
      break;
    case 0x4Au:
      strcpy(a3, "UPDATEFRIEND");
      break;
    case 0x4Bu:
      strcpy(a3, "ADDFRIEND");
      break;
    case 0x4Cu:
      strcpy(a3, "DELFRIEND");
      break;
    case 0x4Du:
      strcpy(a3, "LOGINWAITMODULE");
      break;
    case 0x4Eu:
      strcpy(a3, "LOGINFRIENDS");
      break;
    case 0x4Fu:
      strcpy(a3, "ADDIGNOREFRIEND");
      break;
    case 0x50u:
      strcpy(a3, "DELIGNOREFRIEND");
      break;
    case 0x51u:
      strcpy(a3, "STATUSCHANGE");
      break;
    case 0x52u:
      strcpy(a3, "JOINARENA");
      break;
    case 0x53u:
      strcpy(a3, "LEAVEARENA");
      break;
    case 0x54u:
      strcpy(a3, "IGNORELIST");
      break;
    case 0x55u:
      strcpy(a3, "IGNOREFRIEND");
      break;
    case 0x56u:
      strcpy(a3, "GETARENA");
      break;
    case 0x57u:
      strcpy(a3, "GETSESSION");
      break;
    case 0x58u:
      strcpy(a3, "PAGEPLAYER");
      break;
    case 0x59u:
      strcpy(a3, "FRIENDLIST");
      break;
    case 0x5Au:
      strcpy(a3, "PEERMSG");
      break;
    case 0x5Bu:
      strcpy(a3, "PEERPLAYER");
      break;
    case 0x5Cu:
      strcpy(a3, "DISCONNECTFRIENDS");
      break;
    case 0x5Du:
      strcpy(a3, "JOINWAITMODULE");
      break;
    case 0x5Eu:
      strcpy(a3, "LOGINSESSION");
      break;
    case 0x5Fu:
      strcpy(a3, "DISCONNECTSESSION");
      break;
    case 0x60u:
      strcpy(a3, "PLAYERDISCONNECT");
      break;
    case 0x61u:
      strcpy(a3, "ADVERTISEMENT");
      break;
    case 0x62u:
      strcpy(a3, "MODIFYUSER");
      break;
    case 0x63u:
      strcpy(a3, "STARTGAME");
      break;
    case 0x64u:
      strcpy(a3, "CHANGEVERSION");
      break;
    case 0x65u:
      strcpy(a3, "PAGER");
      break;
    case 0x66u:
      strcpy(a3, "LOGIN");
      break;
    case 0x67u:
      strcpy(a3, "PHOTO");
      break;
    case 0x68u:
      strcpy(a3, "LOGINARENA");
      break;
    case 0x6Au:
      strcpy(a3, "SQLCREATE");
      break;
    case 0x6Bu:
      strcpy(a3, "SQLSELECT");
      break;
    case 0x6Cu:
      strcpy(a3, "SQLDELETE");
      break;
    case 0x6Du:
      strcpy(a3, "SQLSET");
      break;
    case 0x6Eu:
      strcpy(a3, "SQLSTAT");
      break;
    case 0x6Fu:
      strcpy(a3, "SQLQUERY");
      break;
    case 0x7Fu:
      strcpy(a3, "ROUTEURLIST");
      break;
    case 0x83u:
      strcpy(a3, "DISTANCEVECTOR");
      break;
    case 0x84u:
      strcpy(a3, "WRAPPEDMESSAGE");
      break;
    case 0x85u:
      strcpy(a3, "CHANGEFRIEND");
      break;
    case 0x86u:
      strcpy(a3, "NEWRELFRIEND");
      break;
    case 0x87u:
      strcpy(a3, "DELRELFRIEND");
      break;
    case 0x88u:
      strcpy(a3, "NEWIGNOREFRIEND");
      break;
    case 0x89u:
      strcpy(a3, "DELETEIGNOREFRIEND");
      break;
    case 0x8Au:
      strcpy(a3, "ARENACONNECTION");
      break;
    case 0x8Bu:
      strcpy(a3, "ARENADISCONNECTION");
      break;
    case 0x8Cu:
      strcpy(a3, "ARENAWAITMODULE");
      break;
    case 0x8Du:
      strcpy(a3, "ARENANEW");
      break;
    case 0x8Fu:
      strcpy(a3, "NEWBASICGROUP");
      break;
    case 0x90u:
      strcpy(a3, "ARENAREMOVED");
      break;
    case 0x91u:
      strcpy(a3, "DELETEBASICGROUP");
      break;
    case 0x92u:
      strcpy(a3, "SESSIONSBEGIN");
      break;
    case 0x94u:
      strcpy(a3, "GROUPDATA");
      break;
    case 0x97u:
      strcpy(a3, "ARENA_MESSAGE");
      break;
    case 0x9Du:
      strcpy(a3, "ARENALISTREQUEST");
      break;
    case 0x9Eu:
      strcpy(a3, "ROUTERPLAYERNEW");
      break;
    case 0x9Fu:
      strcpy(a3, "BASEGROUPREQUEST");
      break;
    case 0xA6u:
      strcpy(a3, "UPDATEPLAYERPING");
      break;
    case 0xA9u:
      strcpy(a3, "UPDATEGROUPSIZE");
      break;
    case 0xB3u:
      strcpy(a3, "SLEEP");
      break;
    case 0xB4u:
      strcpy(a3, "WAKEUP");
      break;
    case 0xB5u:
      strcpy(a3, "SYSTEMPAGE");
      break;
    case 0xBDu:
      strcpy(a3, "SESSIONOPEN");
      break;
    case 0xBEu:
      strcpy(a3, "SESSIONCLOSE");
      break;
    case 0xC0u:
      strcpy(a3, "LOGINCLANMANAGER");
      break;
    case 0xC1u:
      strcpy(a3, "DISCONNECTCLANMANAGER");
      break;
    case 0xC2u:
      strcpy(a3, "CLANMANAGERPAGE");
      break;
    case 0xC3u:
      strcpy(a3, "UPDATECLANPLAYER");
      break;
    case 0xC4u:
      strcpy(a3, "PLAYERCLANS");
      break;
    case 0xC7u:
      strcpy(a3, "GETPERSISTANTGROUPINFO");
      break;
    case 0xCAu:
      strcpy(a3, "UPDATEGROUPPING");
      break;
    case 0xCBu:
      strcpy(a3, "DEFERREDGAMESTARTED");
      break;
    case 0xCDu:
      strcpy(a3, "BEGINCLIENTHOSTGAME");
      break;
    case 0xD1u:
      strcpy(a3, "LOBBY_MSG");
      break;
    case 0xD2u:
      strcpy(a3, "LOBBYSERVERLOGIN");
      break;
    case 0xD3u:
      strcpy(a3, "SETGROUPSZDATA");
      break;
    case 0xD4u:
      strcpy(a3, "GROUPSZDATA");
      break;
    default:
      sprintf(a3, "%d", type);
      break;
  }
}
```