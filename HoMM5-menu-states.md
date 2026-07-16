The game implements a state machine that manages multiplayer menu screens.

The class naming convention is `NUbi::CState*`, with `NUbi::CStateBase` as a superclass.

## Messages
Each state is a message processor (`CStateBase` inherits from `NUbi::IMessageProcessor`->`NUbi::CMessageProcessorsRegistry`).

On construction, a state gets initialized with `MessageProcessorFun` objects, bound to data structure definitions via template types:
```cpp
NUbi::CStateInRoom *__thiscall NUbi::CStateInRoom::CStateInRoom(NUbi::CStateInRoom *this, CStateBase *a2, int a3)
{
  int v4; // ecx
  int v5; // eax

  if ( a3 )
  {
    this->dword4 = &dword_E08E58;
    this->dword30 = &CObjectBase::`vftable';
    this->dword34 = 0;
    this->dword38 = 0;
  }
  NUbi::CStateBase::CStateBase(this, a2, 0);
  v4 = this->dword4;
  this->vmt = &NUbi::CCompositeState::`vftable';
  *(&this->dword4 + *(v4 + 4)) = &NUbi::CCompositeState::`vftable';
  this->dword28 = 0;
  v5 = this->dword4;
  this->vmt = &NUbi::CStateInRoom::`vftable';
  *(&this->dword4 + *(v5 + 4)) = &NUbi::CStateInRoom::`vftable';
  *(&this->vmt + *(this->dword4 + 4)) = *(this->dword4 + 4) - 44;
  NUbi::CStateInRoom::RegisterCB_ProcessGameLeave(this, this, NUbi::CStateInRoom::ProcessGameLeave, 0, 0);
  sub_4E4600(this, NUbi::CStateInRoom::ProcessSendGameChatMessage, 0, 0);
  sub_4E4680(this, NUbi::CStateInRoom::ProcessGroupRemove, 0, 0);
  sub_4E4700(this, NUbi::CStateInRoom::ProcessGameChange, 0, 0);
  sub_4E4780(this, NUbi::CStateInRoom::ProcessUpdateRoomConfigReply, 0, 0);
  return this;
}
```

```cpp
void __thiscall NUbi::CStateInRoom::RegisterCB_ProcessGameLeave(NUbi::CStateInRoom *this, signed int a2, int cb, int a4, int a5)
{
  // [COLLAPSED LOCAL DECLARATIONS. PRESS KEYPAD CTRL-"+" TO EXPAND]

  fun = Alloc(0x20u);
  if ( fun )
  {
    v7 = &fun->msgProcessorCb;
    *v7 = cb;
    *(v7 + 4) = a4;
    *(v7 + 8) = a5;
    v8 = a2;
    fun->dword4 = 0;
    fun->refCount = 0;
    fun->vmt = &NUbi::CMessageProcessorFun<NUbi::CStateInRoom,NUbi::SGameLeave>::`vftable';
    fun->parentObj = v8;
    v9 = fun;
  }
  else
  {
    v9 = 0;
  }
  a2 = 0x8C29C340;                              // somehow identifies NUbi::SGameLeave, states differ
  v10 = sub_408470(&this->sth, &a2);
  v12 = *v10;
  *v10 = v9;
  if ( v9 )
    ++v9->refCount;
  if ( v12 )
  {
    v13 = v12->count-- == 1;
    if ( v13 )
      sub_B204D0(v12, v11, v9);
  }
}
```

The callbacks often reference documented GS SDK names through log output (e.g. [`LobbySend_LeaveGroup`](https://github.com/StrongPC123/Far-Cry-1-Source-Full/blob/1a41d18ccd9b6a7071a72291d366ec85e66c48c7/Ubisoft.com/GSServices/SDKS64/gs-sdk-base/include/GSClientLibrary.h#L1769)):

```cpp
int __userpurge NUbi::CStateInRoom::ProcessGameLeave@<eax>(int a1@<ecx>, CUbiMachine *a2@<ebp>, int a3)
{
  // [COLLAPSED LOCAL DECLARATIONS. PRESS KEYPAD CTRL-"+" TO EXPAND]

  v4 = sub_40DC90(a1);
  ctx = *(_RTDynamicCast(v4, 0, &NUbi::CStateBase `RTTI Type Descriptor', &NUbi::CUbiMachine `RTTI Type Descriptor', 0)
        + 44);
  AllocString(&Memory, "NUbi::CStateInRoom::ProcessGameLeave: ");
  iLobbyServerID = ctx->lobbySrvId;
  iGroupID = ctx->roomInfo.iGroupID;
  v28 = 0;
  v8 = String::WriteToGsLogStream(&Memory, a2);
  v9 = GSLogStream::WriteString(v8, a2, "LobbySend_LeaveGroup(");
  v10 = GSLogStream::WriteInt(v9, iGroupID);
  v11 = GSLogStream::WriteString(v10, a2, ",");
  v12 = GSLogStream::WriteInt(v11, iLobbyServerID);
  GSLogStream::WriteString(v12, a2, ")");
  ...
```

## Data structures
`MessageProcessorFun` uses data structures to pass arguments into the registered callbacks. This list also contains other structures (game version 1.60).

| ID | Class |
|:--:|:------------:|
| 0x8C299BC1 | NUbi::SLoginRcv_AccountCreationResult |
| 0x8C299C00 | NUbi::SLoginRcv_LoginRouterResult |
| 0x8C299C01 | NUbi::SLoginRcv_JoinWaitModuleResult |
| 0x8C299C02 | NUbi::SLoginRcv_LoginWaitModuleResult |
| 0x8C299C03 | NUbi::SPSRcv_LoginResult |
| 0x8C299C04 | NUbi::SLobbyRcv_LoginReply |
| 0x8C299C05 | NUbi::SLobbyRcv_NewLobby |
| 0x8C299C06 | NUbi::SLobbyRcv_JoinLobbyReply |
| 0x8C299C07 | NUbi::SLobbyRcv_NewRoom |
| 0x8C299C08 | NUbi::SLobbyRcv_JoinRoomReply |
| 0x8C299C09 | NUbi::SLobbyRcv_CreateRoomReply |
| 0x8C299C0A | NUbi::SLobbyRcv_RoomInfo |
| 0x8C299C0B | NUbi::SLobbyRcv_MemberJoined |
| 0x8C299C0C | NUbi::SLobbyRcv_MemberLeave |
| 0x8C299C0D | NUbi::SLobbyRcv_GroupLeaveReply |
| 0x8C299C0E | NUbi::SLobbyRcv_SetPlayerInfoReply |
| 0x8C299C10 | NUbi::SLobbyRcv_GroupRemove |
| 0x8C299C11 | NUbi::SLobbyRcv_PlayerKickReply |
| 0x8C299C12 | NUbi::SLobbyRcv_KickOut |
| 0x8C299C13 | NUbi::SLobbyRcv_UpdateRoomConfigReply |
| 0x8C299C14 | NUbi::SLobbyRcv_PlayerInfoUpdate |
| 0x8C299C80 | NUbi::SPSRcv_GetDataReply |
| 0x8C29A400 | NUbi::SInit |
| 0x8C29A440 | NUbi::SReset |
| 0x8C29A441 | NUbi::SLogin |
| 0x8C29BAC0 | NUbi::SLobbyEnter |
| 0x8C29BB40 | NUbi::SLoginRcv_LoginDisconnection |
| 0x8C29BC80 | NUbi::SGameEnter |
| 0x8C29BD00 | NUbi::SNAT_RequestFinished |
| 0x8C29C340 | NUbi::SGameLeave |
| 0x8C29C440 | NUbi::SGameCreate |
| 0x8C29D280 | NUbi::SGameChange |
| 0x8C29D281 | NUbi::SLobbyLeave |
| 0x8C29D340 | NUbi::SSendGameChatMessage |
| 0x8C29D380 | NUbi::SIRCRcv_PublicMessage2 (+private) |
| 0x8C29D400 | NUbi::SIRCRcv_Welcome |
| 0x8C2A7385 | NUbi::NLAN::SDriverNewClient |
| 0x8C2A7386 | NUbi::NLAN::SDriverRemoveClient |
| 0x8C2A8B40 | NUbi::SStep |
| 0x8C2A9340 | NUbi::NLAN::SDriverPacket |
| 0x8C2A9380 | NUbi::NLAN::SEnterGameRequestPacket |
| 0x8C2A9381 | NUbi::NLAN::SEnterGameAllowedPacket |
| 0x8C2A93C0 | NUbi::NLAN::SDriverKicked |
| 0x8C2A9AC0 | NUbi::NLAN::SUpdateGamesListWithOwnGame |
| 0x8C2A9C00 | NUbi::NLAN::SGameInfoPacket |
| 0x8C2AA380 | NUbi::NLAN::SLeaveGamePacket |
| 0x8C2AAB80 | NUbi::SIRCRcv_OnError |
| 0x8C2AAB81 | NUbi::SIRCRcv_PlayerLeaveChannel2 |
| 0x8C2AC2C0 | NUbi::SIRCKickedForFlood |
| 0x8C2ACC02 | NUbi::SPSRcv_SetDataReply |
| 0x8C2ACC40 | NUbi::SSaveProfile |
| 0x8C2ACC41 | NUbi::SLoadProfile |
| 0x8C2AFC40 | NUbi::SLobbyRcv_PlayerStatusUpdate |
| 0x8C2B0B80 | NUbi::SLobbyRcv_StartGameReply |
| 0x8C2B0B81 | NUbi::SLobbyRcv_GameReadyReply |
| 0x8C2B0C40 | NUbi::SGameStart |
| 0x8C2B0C41 | NUbi::SGameFinish |
| 0x8C2B0C43 | NUbi::SLobbyRcv_GameStarted |
| 0x8C2B74C0 | NUbi::NLAN::SDriverIPNetworkBroadcast |
| 0x8C2B7BC0 | NUbi::NLAN::SGameChatPacket |
| 0x8C2C7C81 | NUbi::SLobbyRcv_MatchStarted |
| 0x8C2C8440 | NUbi::SLobbyRcv_MasterChanged |
| 0x8C2C8C80 | NUbi::SLobbyRcv_SubmitMatchResultReply |
| 0x8C2C9B00 | NUbi::SLobbyRcv_FinalMatchResults |
| 0x8C2C9C40 | NUbi::SLobbyRcv_MatchFinishReply |
| 0x8C2CDC40 | NUbi::SLobbyRcv_LobbyInfo |
| 0x8C2CEB80 | NUbi::SSelfProcessingMessage |
| 0x8C315340 | NUbi::SGetLadderRow |
| 0x8C315480 | NUbi::SLadderQueryRcv_RequestReply |
| 0x8C316440 | NUbi::SSendLobbyChatMessage |
| 0x8C32E3C0 | NUbi::NLAN::SEnterGameDeniedPacket |
| 0x8C334B00 | NUbi::SFriendsRcv_LoginResult |
| 0x8C334B01 | NUbi::SFriendsRcv_AddFriend |
| 0x8C334B02 | NUbi::SFriendsRcv_DelFriend |
| 0x8C334B03 | NUbi::SFriendsRcv_UpdateFriend |
| 0x8C334B80 | NUbi::SAddToFriends |
| 0x8C334B81 | NUbi::SRemoveFromFriends |
| 0x8C336C40 | NUbi::SLoginRcv_PlayerInfo |
| 0x8C33F300 | NUbi::SUpdateLobbiesCache |
| 0x8C3464C0 | NUbi::SActivateCDKey |
| 0x8C3464C1 | NUbi::SRcvActivationID |
| 0x8C346500 | NUbi::SRcvAuthorizationID |
| 0x8C349300 | NUbi::SRcvValidationResponse |
| 0x8C349301 | NUbi::SRcvPlayerStatusRequest |


|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |