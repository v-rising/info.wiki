Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_PreviousStatus
		Type: Epic.OnlineServices.Friends.FriendsStatus
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_CurrentStatus
		Type: Epic.OnlineServices.Friends.FriendsStatus
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x04D23620
		Ram Offset 0x184d24220
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x04D23690
		Ram Offset 0x184d24290
		Virtual Method Slot: 65535

	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x04D23710
		Ram Offset 0x184d24310
		Virtual Method Slot: 65535

	Method: get_PreviousStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Friends.FriendsStatus
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: get_CurrentStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Friends.FriendsStatus
		File Offset 0x00DA8170
		Ram Offset 0x180da8d70
		Virtual Method Slot: 65535
