Type: VivoxUnity.Private.ChannelSession:
	Base Class: 
		System.Object

	Interfaces:
		VivoxUnity.IChannelSession
		VivoxUnity.IKeyedItemNotifyPropertyChanged`1<VivoxUnity.ChannelId>
		System.ComponentModel.INotifyPropertyChanged

	Nested Types:
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass33_0
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass35_0
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass36_0
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass36_1
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass36_2
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass86_0

	Field: _loginSession
		Type: VivoxUnity.Private.LoginSession
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _sessionHandle
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _participants
		Type: VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _messageLog
		Type: VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IChannelTextMessage>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _sessionArchive
		Type: VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.ISessionArchiveMessage>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _transcribedLog
		Type: VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.ITranscribedMessage>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _sessionArchiveResult
		Type: VivoxUnity.Private.ArchiveQueryResult
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _audioState
		Type: VivoxUnity.ConnectionState
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _textState
		Type: VivoxUnity.ConnectionState
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: _channelState
		Type: VivoxUnity.ConnectionState
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _nextTextId
		Type: System.Int32
		Offset in Defining Type: 0x54
		Has Default: False

	Field: _nextTranscriptiontId
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _deleted
		Type: System.Boolean
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: PropertyChanged
		Type: System.ComponentModel.PropertyChangedEventHandler
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <GroupId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <Key>k__BackingField
		Type: VivoxUnity.ChannelId
		Offset in Defining Type: 0x70
		Has Default: False

	Method: add_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0348BF40
		Ram Offset 0x18348d140
		Virtual Method Slot: 17

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: remove_PropertyChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0348BFE0
		Ram Offset 0x18348d1e0
		Virtual Method Slot: 18

		Parameter 0:
			Name: value
			Type: System.ComponentModel.PropertyChangedEventHandler
			Default Value: 
	Method: AlreadyDone:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03487F20
		Ram Offset 0x183489120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connect
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: state
			Type: VivoxUnity.ConnectionState
			Default Value: 
	Method: AssertSessionNotDeleted:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03487F50
		Ram Offset 0x183489150
		Virtual Method Slot: 65535

	Method: CheckSessionConnection:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03488800
		Ram Offset 0x183489a00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0348BB40
		Ram Offset 0x18348cd40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loginSession
			Type: VivoxUnity.Private.LoginSession
			Default Value: 
		Parameter 1:
			Name: channelId
			Type: VivoxUnity.ChannelId
			Default Value: 
		Parameter 2:
			Name: groupId
			Type: System.String
			Default Value: 
	Method: InstanceOnLoginSessionPropertyChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0348B450
		Ram Offset 0x18348c650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sender
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: args
			Type: System.ComponentModel.PropertyChangedEventArgs
			Default Value: 
	Method: InstanceOnEventMessageReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0348AFF0
		Ram Offset 0x18348c1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleParticipantAdded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03489180
		Ram Offset 0x18348a380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleParticipantRemoved:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03489490
		Ram Offset 0x18348a690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleParticipantUpdated:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03489630
		Ram Offset 0x18348a830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleMediaStreamUpdated:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03488F10
		Ram Offset 0x18348a110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleTextStreamUpdated:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0348AE60
		Ram Offset 0x18348c060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleSessionRemoved:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0348A7D0
		Ram Offset 0x18348b9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleSessionMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0348A400
		Ram Offset 0x18348b600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleSessionArchiveMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03489CD0
		Ram Offset 0x18348aed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleSessionArchiveQueryEnd:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0348A130
		Ram Offset 0x18348b330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: HandleSessionTranscribedMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0348AA90
		Ram Offset 0x18348bc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventMessage
			Type: vx_evt_base_t
			Default Value: 
	Method: BeginConnect:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x03487FF0
		Ram Offset 0x1834891f0
		Virtual Method Slot: 10

		Parameter 0:
			Name: connectAudio
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: connectText
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: switchTransmission
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: accessToken
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: EndConnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03488DC0
		Ram Offset 0x183489fc0
		Virtual Method Slot: 11

		Parameter 0:
			Name: ar
			Type: System.IAsyncResult
			Default Value: 
	Method: Disconnect:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x03488A90
		Ram Offset 0x183489c90
		Virtual Method Slot: 12

		Parameter 0:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: BeginSetAudioConnected:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x03488460
		Ram Offset 0x183489660
		Virtual Method Slot: 13

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: switchTransmission
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
	Method: EndSetAudioConnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03488E60
		Ram Offset 0x18348a060
		Virtual Method Slot: 14

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 
	Method: get_SessionHandle:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 4

	Method: get_GroupId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C829B0
		Ram Offset 0x180c83bb0
		Virtual Method Slot: 65535

	Method: get_Key:
		Accessibility: Public
		Return Type: VivoxUnity.ChannelId
		File Offset 0x00C71E50
		Ram Offset 0x180c73050
		Virtual Method Slot: 16

	Method: get_AudioState:
		Accessibility: Public
		Return Type: VivoxUnity.ConnectionState
		File Offset 0x00C74630
		Ram Offset 0x180c75830
		Virtual Method Slot: 5

	Method: set_AudioState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0348C080
		Ram Offset 0x18348d280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.ConnectionState
			Default Value: 
	Method: get_TextState:
		Accessibility: Public
		Return Type: VivoxUnity.ConnectionState
		File Offset 0x00C76AC0
		Ram Offset 0x180c77cc0
		Virtual Method Slot: 6

	Method: set_TextState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0348C1C0
		Ram Offset 0x18348d3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.ConnectionState
			Default Value: 
	Method: get_ChannelState:
		Accessibility: Public
		Return Type: VivoxUnity.ConnectionState
		File Offset 0x00C76BB0
		Ram Offset 0x180c77db0
		Virtual Method Slot: 7

	Method: set_ChannelState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0348C130
		Ram Offset 0x18348d330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.ConnectionState
			Default Value: 
	Method: get_Participants:
		Accessibility: Public
		Return Type: VivoxUnity.IReadOnlyDictionary`2<System.String, VivoxUnity.IParticipant>
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 8

	Method: get_Channel:
		Accessibility: Public
		Return Type: VivoxUnity.ChannelId
		File Offset 0x00C71E50
		Ram Offset 0x180c73050
		Virtual Method Slot: 9

	Method: Set3DPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0348B520
		Ram Offset 0x18348c720
		Virtual Method Slot: 15

		Parameter 0:
			Name: speakerPos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: listenerPos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: listenerAtOrient
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: listenerUpOrient
			Type: UnityEngine.Vector3
			Default Value: 
	Method: Delete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03488920
		Ram Offset 0x183489b20
		Virtual Method Slot: 65535
