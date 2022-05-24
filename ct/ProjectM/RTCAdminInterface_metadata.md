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
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: CopyUserTokenByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x028F3470
		Ram Offset 0x1828f4670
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
		File Offset 0x028F3570
		Ram Offset 0x1828f4770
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
		File Offset 0x028F3670
		Ram Offset 0x1828f4870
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
		File Offset 0x028F3990
		Ram Offset 0x1828f4b90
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
		File Offset 0x028F3AD0
		Ram Offset 0x1828f4cd0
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
		File Offset 0x028F37B0
		Ram Offset 0x1828f49b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryJoinRoomTokenCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F3850
		Ram Offset 0x1828f4a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnSetParticipantHardMuteCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028F38F0
		Ram Offset 0x1828f4af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 