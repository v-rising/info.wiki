Type: Epic.OnlineServices.RTCAdmin.RTCAdminInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: CopyusertokenbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: CopyusertokenbyuseridApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: KickApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: QueryjoinroomtokenApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: SetparticipanthardmuteApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UsertokenApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047815B0
		Ram Offset 0x1847821b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: CopyUserTokenByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04AFAAE0
		Ram Offset 0x184afb6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAdmin.CopyUserTokenByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outUserToken
			Type: Epic.OnlineServices.RTCAdmin.UserToken
			Default Value: 
	Method: CopyUserTokenByUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04AFABE0
		Ram Offset 0x184afb7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAdmin.CopyUserTokenByUserIdOptions
			Default Value: 
		Parameter 1:
			Name: outUserToken
			Type: Epic.OnlineServices.RTCAdmin.UserToken
			Default Value: 
	Method: Kick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFACE0
		Ram Offset 0x184afb8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAdmin.KickOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAdmin.OnKickCompleteCallback
			Default Value: 
	Method: QueryJoinRoomToken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFB000
		Ram Offset 0x184afbc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAdmin.OnQueryJoinRoomTokenCompleteCallback
			Default Value: 
	Method: SetParticipantHardMute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFB140
		Ram Offset 0x184afbd40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.RTCAdmin.OnSetParticipantHardMuteCompleteCallback
			Default Value: 
	Method: OnKickCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFAE20
		Ram Offset 0x184afba20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryJoinRoomTokenCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFAEC0
		Ram Offset 0x184afbac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSetParticipantHardMuteCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04AFAF60
		Ram Offset 0x184afbb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 