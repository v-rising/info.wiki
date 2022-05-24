Type: VivoxUnity.Private.LoginSession:
	Base Class: 
		System.Object

	Interfaces:
		VivoxUnity.ILoginSession
		VivoxUnity.IKeyedItemNotifyPropertyChanged`1<VivoxUnity.AccountId>
		System.ComponentModel.INotifyPropertyChanged

	Nested Types:
		VivoxUnity.Private.LoginSession/<>c__DisplayClass87_0
		VivoxUnity.Private.LoginSession/<>c__DisplayClass90_0
		VivoxUnity.Private.LoginSession/<>c__DisplayClass130_0
		VivoxUnity.Private.LoginSession/<>c__DisplayClass131_0
		VivoxUnity.Private.LoginSession/<>c__DisplayClass132_0

	Field: _accountHandle
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _groupHandle
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _client
		Type: VivoxUnity.Client
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _state
		Type: VivoxUnity.LoginState
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _transmissionType
		Type: VivoxUnity.TransmissionMode
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: _isInjectingAudio
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _channelSessions
		Type: VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.ChannelId,VivoxUnity.IChannelSession,VivoxUnity.Private.ChannelSession>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _transmittingChannel
		Type: VivoxUnity.ChannelId
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _channelsToDelete
		Type: System.Collections.Generic.List`1<VivoxUnity.ChannelId>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _blockedSubscriptions
		Type: VivoxUnity.Common.ReadWriteHashSet`1<VivoxUnity.AccountId>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _allowedSubscriptions
		Type: VivoxUnity.Common.ReadWriteHashSet`1<VivoxUnity.AccountId>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _presenceSubscriptions
		Type: VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.IPresenceSubscription,VivoxUnity.Private.PresenceSubscription>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _directedMessages
		Type: VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IDirectedTextMessage>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _failedDirectedMessages
		Type: VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IFailedDirectedTextMessage>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _accountArchive
		Type: VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IAccountArchiveMessage>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _directedMessageResult
		Type: VivoxUnity.Private.DirectedMessageResult
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _accountArchiveResult
		Type: VivoxUnity.Private.ArchiveQueryResult
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _crossMutedCommunications
		Type: VivoxUnity.Common.ReadWriteHashSet`1<VivoxUnity.AccountId>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _incomingSubscriptionRequests
		Type: VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.AccountId>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _participantPropertyFrequency
		Type: VivoxUnity.ParticipantPropertyUpdateFrequency
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _ttsSubSystem
		Type: VivoxUnity.ITextToSpeech
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: PropertyChanged
		Type: System.ComponentModel.PropertyChangedEventHandler
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <Key>k__BackingField
		Type: VivoxUnity.AccountId
		Offset in Defining Type: 0xB8
		Has Default: False

	Method: add_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01970B20
		Ram Offset 0x181971720
		Virtual Method Slot: 15

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: remove_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01970BC0
		Ram Offset 0x1819717c0
		Virtual Method Slot: 16

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01970460
		Ram Offset 0x181971060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: client
			Type: VivoxUnity.Client
			Default Value: 
		Parameter 1:
			Name: accountId
			Type: VivoxUnity.AccountId
			Default Value: 
	Method: Instance_EventMessageReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196F350
		Ram Offset 0x18196ff50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleMediaComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0196EBE0
		Ram Offset 0x18196f7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleBuddyPresenceEvt:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196E610
		Ram Offset 0x18196f210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleUserToUserMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196F050
		Ram Offset 0x18196fc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleAccountLoginStateChangeEvt:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196DFC0
		Ram Offset 0x18196ebc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleSubscription:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196EE60
		Ram Offset 0x18196fa60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleAccountArchiveMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196D310
		Ram Offset 0x18196df10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleAccountArchiveQueryEnd:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196DC80
		Ram Offset 0x18196e880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleAccountSendMessageFailed:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196E2B0
		Ram Offset 0x18196eeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: get_AccountHandle:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: get_LoginSessionId:
		Accessibility: Public
		Return Type: VivoxUnity.AccountId
		File Offset 0x00CD07D0
		Ram Offset 0x180cd13d0
		Virtual Method Slot: 6

	Method: get_TTS:
		Accessibility: Public
		Return Type: VivoxUnity.ITextToSpeech
		File Offset 0x006138F0
		Ram Offset 0x1806144f0
		Virtual Method Slot: 7

	Method: get_ChannelSessions:
		Accessibility: Public
		Return Type: VivoxUnity.IReadOnlyDictionary`2<VivoxUnity.ChannelId, VivoxUnity.IChannelSession>
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 17

	Method: get_Key:
		Accessibility: Public
		Return Type: VivoxUnity.AccountId
		File Offset 0x00CD07D0
		Ram Offset 0x180cd13d0
		Virtual Method Slot: 14

	Method: get_State:
		Accessibility: Public
		Return Type: VivoxUnity.LoginState
		File Offset 0x00BD09C0
		Ram Offset 0x180bd15c0
		Virtual Method Slot: 4

	Method: set_State:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01970D00
		Ram Offset 0x181971900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.LoginState
			Default Value: 
	Method: set_IsInjectingAudio:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01970C60
		Ram Offset 0x181971860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_TransmissionType:
		Accessibility: Public
		Return Type: VivoxUnity.TransmissionMode
		File Offset 0x00BD09D0
		Ram Offset 0x180bd15d0
		Virtual Method Slot: 5

	Method: BeginLogin:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x0196C6D0
		Ram Offset 0x18196d2d0
		Virtual Method Slot: 8

		Parameter 0:
			Name: server
			Type: System.Uri
			Default Value: 
		Parameter 1:
			Name: accessToken
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: subscriptionMode
			Type: VivoxUnity.SubscriptionMode
			Default Value: 
		Parameter 3:
			Name: presenceSubscriptions
			Type: VivoxUnity.IReadOnlyHashSet`1<VivoxUnity.AccountId>
			Default Value: 
		Parameter 4:
			Name: blockedPresenceSubscriptions
			Type: VivoxUnity.IReadOnlyHashSet`1<VivoxUnity.AccountId>
			Default Value: 
		Parameter 5:
			Name: allowedPresenceSubscriptions
			Type: VivoxUnity.IReadOnlyHashSet`1<VivoxUnity.AccountId>
			Default Value: 
		Parameter 6:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: Login:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196F620
		Ram Offset 0x181970220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accessToken
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: connectorHandle
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: ar
			Type: VivoxUnity.AsyncNoResult
			Default Value: 
		Parameter 3:
			Name: mode
			Type: System.Nullable`1<VivoxUnity.SubscriptionMode>
			Default Value: 
	Method: Logout:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0196F8C0
		Ram Offset 0x1819704c0
		Virtual Method Slot: 13

	Method: EndLogin:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0196D0E0
		Ram Offset 0x18196dce0
		Virtual Method Slot: 9

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: GetChannelSession:
		Accessibility: Public
		Return Type: VivoxUnity.IChannelSession
		File Offset 0x0196D180
		Ram Offset 0x18196dd80
		Virtual Method Slot: 10

		Parameter 0:
			Name: channelId
			Type: VivoxUnity.ChannelId
			Default Value: 
	Method: DeleteChannelSession:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0196CD30
		Ram Offset 0x18196d930
		Virtual Method Slot: 11

		Parameter 0:
			Name: channelId
			Type: VivoxUnity.ChannelId
			Default Value: 
	Method: WaitDeleteChannelSession:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01970350
		Ram Offset 0x181970f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelId
			Type: VivoxUnity.ChannelId
			Default Value: 
	Method: CheckConnection:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196C970
		Ram Offset 0x18196d570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sender
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: args
			Type: System.ComponentModel.PropertyChangedEventArgs
			Default Value: 
	Method: AssertLoggedIn:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196C590
		Ram Offset 0x18196d190
		Virtual Method Slot: 65535

	Method: AssertLoggedOut:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196C630
		Ram Offset 0x18196d230
		Virtual Method Slot: 65535

	Method: ClearTransmittingChannel:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0196CCE0
		Ram Offset 0x18196d8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelId
			Type: VivoxUnity.ChannelId
			Default Value: 
	Method: Cleanup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196CB20
		Ram Offset 0x18196d720
		Virtual Method Slot: 65535

	Method: SetTransmissionMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0196FC50
		Ram Offset 0x181970850
		Virtual Method Slot: 12

		Parameter 0:
			Name: mode
			Type: VivoxUnity.TransmissionMode
			Default Value: 
		Parameter 1:
			Name: singleChannel
			Type: VivoxUnity.ChannelId
			Default Value: 
	Method: SetTransmission:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0196FF20
		Ram Offset 0x181970b20
		Virtual Method Slot: 65535

	Method: SetTransmitting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01970160
		Ram Offset 0x181970d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: VivoxUnity.ChannelId
			Default Value: 
	Method: SetNoSessionTransmitting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196FB10
		Ram Offset 0x181970710
		Virtual Method Slot: 65535

	Method: SetAllSessionsTransmitting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0196F9E0
		Ram Offset 0x1819705e0
		Virtual Method Slot: 65535
