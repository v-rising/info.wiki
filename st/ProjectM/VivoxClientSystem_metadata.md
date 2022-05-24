Type: ProjectM.VivoxClientSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.VivoxClientSystem/<>c__DisplayClass70_0
		ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
		ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
		ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
		ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5

	Static Field: _Instance
		Type: ProjectM.VivoxClientSystem
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: <APIEndpoint>k__BackingField
		Type: System.Uri
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: NoVOIPServer
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: InternalState
		Type: ProjectM.VoiceInternalState
		Offset in Defining Type: 0x14
		Has Default: False

	Field: _SoundSettings
		Type: ProjectM.SoundSettings
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: ShouldDisconnect
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: UsePushToTalk
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Static Field: TryConnect
		Type: System.Boolean
		Offset in Defining Type: 0x1A
		Has Default: False

	Static Field: LoggingIn
		Type: System.Action`1<VivoxUnity.ILoginSession>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ClientSettings
		Type: ProjectM.ClientSettings
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: LoggedIn
		Type: System.Action`1<VivoxUnity.ILoginSession>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Client
		Type: VivoxUnity.Client
		Offset in Defining Type: 0x30
		Has Default: False

	Static Field: LoggedOut
		Type: System.Action`1<VivoxUnity.ILoginSession>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: LoginSession
		Type: VivoxUnity.ILoginSession
		Offset in Defining Type: 0x38
		Has Default: False

	Static Field: LoggingOut
		Type: System.Action`1<VivoxUnity.ILoginSession>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ChannelSession
		Type: VivoxUnity.IChannelSession
		Offset in Defining Type: 0x40
		Has Default: False

	Field: VoiceChannelHandler
		Type: ProjectM.VoiceChannelHandler
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ChannelHandler
		Type: ProjectM.ChannelHandler
		Offset in Defining Type: 0x50
		Has Default: False

	Field: CurrentVolume
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: IsClientInitialized
		Type: System.Boolean
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: LoggingEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x5D
		Has Default: False

	Field: ShouldSendChannelEvent
		Type: System.Boolean
		Offset in Defining Type: 0x5E
		Has Default: False

	Field: TalkPressed
		Type: System.Boolean
		Offset in Defining Type: 0x5F
		Has Default: False

	Field: SinceLastPosUpdate
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: TimeSinceRequest
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: Username
		Type: System.String
		Offset in Defining Type: 0x68
		Has Default: False

	Field: VivoxDomain
		Type: System.String
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Issuer
		Type: System.String
		Offset in Defining Type: 0x78
		Has Default: False

	Field: ServerChannel
		Type: System.String
		Offset in Defining Type: 0x80
		Has Default: False

	Field: IsSpeaking
		Type: System.Boolean
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _CameraUserQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x100
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x110
		Has Default: False

	Field: <>OnUpdate_LambdaJob5_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x118
		Has Default: False

	Field: <>OnUpdate_LambdaJob5_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x128
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_35
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x130
		Has Default: False

	Method: get_APIEndpoint:
		Accessibility: Public
		Return Type: System.Uri
		File Offset 0x04A65E50
		Ram Offset 0x184a66a50
		Virtual Method Slot: 65535

	Method: set_APIEndpoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A662B0
		Ram Offset 0x184a66eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Uri
			Default Value: 
	Method: add_LoggingIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A65C50
		Ram Offset 0x184a66850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.ILoginSession>
			Default Value: 
	Method: remove_LoggingIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A660B0
		Ram Offset 0x184a66cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.ILoginSession>
			Default Value: 
	Method: add_LoggedIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A65A50
		Ram Offset 0x184a66650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.ILoginSession>
			Default Value: 
	Method: remove_LoggedIn:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A65EB0
		Ram Offset 0x184a66ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.ILoginSession>
			Default Value: 
	Method: add_LoggedOut:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A65B50
		Ram Offset 0x184a66750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.ILoginSession>
			Default Value: 
	Method: remove_LoggedOut:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A65FB0
		Ram Offset 0x184a66bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.ILoginSession>
			Default Value: 
	Method: add_LoggingOut:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A65D50
		Ram Offset 0x184a66950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.ILoginSession>
			Default Value: 
	Method: remove_LoggingOut:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A661B0
		Ram Offset 0x184a66db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<VivoxUnity.ILoginSession>
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A618F0
		Ram Offset 0x184a624f0
		Virtual Method Slot: 13

	Method: TryLoginToVivox:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A63BB0
		Ram Offset 0x184a647b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A60D80
		Ram Offset 0x184a61980
		Virtual Method Slot: 5

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A63A90
		Ram Offset 0x184a64690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetDevices:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04A5EFF0
		Ram Offset 0x184a5fbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: System.Collections.Generic.List`1<System.Tuple`2<System.String, System.String>>
			Default Value: 
		Parameter 1:
			Name: Input
			Type: System.Boolean
			Default Value: 
	Method: SetDevice:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A63170
		Ram Offset 0x184a63d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: devicekey
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: Input
			Type: System.Boolean
			Default Value: 
	Method: InitializeClient:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A5F730
		Ram Offset 0x184a60330
		Virtual Method Slot: 65535

	Method: SubscribeToVivoxEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A636B0
		Ram Offset 0x184a642b0
		Virtual Method Slot: 65535

	Method: LoginToVivox:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A5FD60
		Ram Offset 0x184a60960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: token
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: issuer
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: domain
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: joinMuted
			Type: System.Boolean
			Default Value: False
	Method: LogoutOfVivox:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A600D0
		Ram Offset 0x184a60cd0
		Virtual Method Slot: 65535

	Method: JoinChannel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A5F950
		Ram Offset 0x184a60550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: token
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: channelSIP
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: switchTransmissionToThisChannel
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: joinMuted
			Type: System.Boolean
			Default Value: False
	Method: LeaveChannel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A5FC40
		Ram Offset 0x184a60840
		Virtual Method Slot: 65535

	Method: Subscribe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A639F0
		Ram Offset 0x184a645f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loginSession
			Type: VivoxUnity.ILoginSession
			Default Value: 
	Method: Unsubscribe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A658D0
		Ram Offset 0x184a664d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loginSession
			Type: VivoxUnity.ILoginSession
			Default Value: 
	Method: OnLoggingIn:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A61170
		Ram Offset 0x184a61d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loginSession
			Type: VivoxUnity.ILoginSession
			Default Value: 
	Method: OnLoggedIn:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A60F00
		Ram Offset 0x184a61b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loginSession
			Type: VivoxUnity.ILoginSession
			Default Value: 
	Method: OnLoggingOut:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A61280
		Ram Offset 0x184a61e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loginSession
			Type: VivoxUnity.ILoginSession
			Default Value: 
	Method: OnLoggedOut:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A61030
		Ram Offset 0x184a61c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loginSession
			Type: VivoxUnity.ILoginSession
			Default Value: 
	Method: OnVoiceConnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A62F60
		Ram Offset 0x184a63b60
		Virtual Method Slot: 16

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnVoiceConnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A62E70
		Ram Offset 0x184a63a70
		Virtual Method Slot: 17

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnVoiceDisconnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A630C0
		Ram Offset 0x184a63cc0
		Virtual Method Slot: 18

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnVoiceDisconnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A63010
		Ram Offset 0x184a63c10
		Virtual Method Slot: 19

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelConnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A602B0
		Ram Offset 0x184a60eb0
		Virtual Method Slot: 20

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelConnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A60180
		Ram Offset 0x184a60d80
		Virtual Method Slot: 21

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelDisconnecting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A60410
		Ram Offset 0x184a61010
		Virtual Method Slot: 22

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnChannelDisconnected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A60360
		Ram Offset 0x184a60f60
		Virtual Method Slot: 23

		Parameter 0:
			Name: channelSession
			Type: VivoxUnity.IChannelSession
			Default Value: 
	Method: OnLoginPropertyChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A61390
		Ram Offset 0x184a61f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sender
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: propArgs
			Type: System.ComponentModel.PropertyChangedEventArgs
			Default Value: 
	Method: AdjustVolume:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A5EED0
		Ram Offset 0x184a5fad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: devices
			Type: VivoxUnity.IAudioDevices
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 14

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A5F6D0
		Ram Offset 0x184a602d0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A618A0
		Ram Offset 0x184a624a0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0082C800
		Ram Offset 0x18082d400
		Virtual Method Slot: 7

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A60E50
		Ram Offset 0x184a61a50
		Virtual Method Slot: 9

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A65970
		Ram Offset 0x184a66570
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__43_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A64020
		Ram Offset 0x184a64c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: loginEvent
			Type: ProjectM.Network.VivoxServerRejectEvent
			Default Value: 
	Method: <OnUpdate>b__43_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A640B0
		Ram Offset 0x184a64cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: loginEvent
			Type: ProjectM.Network.VivoxServerLoginEvent
			Default Value: 
	Method: <OnUpdate>b__43_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A640B0
		Ram Offset 0x184a64cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: loginEvent
			Type: ProjectM.Network.VivoxServerChannelEvent
			Default Value: 
	Method: <OnUpdate>b__43_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A640E0
		Ram Offset 0x184a64ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: loginEvent
			Type: ProjectM.Network.VivoxServerLoginEvent
			Default Value: 
	Method: <OnUpdate>b__43_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A64510
		Ram Offset 0x184a65110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: channelEvent
			Type: ProjectM.Network.VivoxServerChannelEvent
			Default Value: 
	Method: <OnUpdate>b__43_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A64710
		Ram Offset 0x184a65310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: characterVoice
			Type: ProjectM.CharacterVoiceActivity
			Default Value: 
	Method: <OnUpdate>b__43_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A64CD0
		Ram Offset 0x184a658d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ar
			Type: System.IAsyncResult
			Default Value: 
	Method: <OnUpdate>b__43_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A64DC0
		Ram Offset 0x184a659c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ar
			Type: System.IAsyncResult
			Default Value: 
	Method: <SetDevice>b__48_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A64EB0
		Ram Offset 0x184a65ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ar
			Type: System.IAsyncResult
			Default Value: 
	Method: <SetDevice>b__48_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A64FA0
		Ram Offset 0x184a65ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ar
			Type: System.IAsyncResult
			Default Value: 
	Method: <LoginToVivox>b__51_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A63F30
		Ram Offset 0x184a64b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ar
			Type: System.IAsyncResult
			Default Value: 
	Method: <JoinChannel>b__53_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A63C70
		Ram Offset 0x184a64870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ar
			Type: System.IAsyncResult
			Default Value: 
	Method: <JoinChannel>b__53_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A63E10
		Ram Offset 0x184a64a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: asyncres
			Type: System.IAsyncResult
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04A604C0
		Ram Offset 0x184a610c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A65090
		Ram Offset 0x184a65c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A651F0
		Ram Offset 0x184a65df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A65350
		Ram Offset 0x184a65f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob3_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A654B0
		Ram Offset 0x184a660b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob4_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A65610
		Ram Offset 0x184a66210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob5_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A65770
		Ram Offset 0x184a66370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 