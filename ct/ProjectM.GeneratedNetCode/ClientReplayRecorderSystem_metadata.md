Type: ProjectM.Replays.ClientReplayRecorderSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Replays.ClientReplayRecorderSystem/RecordingState
		ProjectM.Replays.ClientReplayRecorderSystem/<>c__DisplayClass22_0
		ProjectM.Replays.ClientReplayRecorderSystem/<>c
		ProjectM.Replays.ClientReplayRecorderSystem/<>c__DisplayClass26_0
		ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0
		ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0
		ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordInputCommand_LambdaJob0
		ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordDataReceived_LambdaJob0

	Static Field: SNAPSHOT_INTERVAL_SECONDS
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Field: _CurrentReplayFileName
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _StreamWriter
		Type: System.IO.StreamWriter
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ReplayWriter
		Type: System.IO.BinaryWriter
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _RecordingStartTime
		Type: System.Double
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Time
		Type: System.Double
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _LastTime
		Type: System.Double
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _NumOfSnapshots
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ReplaySnapshotEvent
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _HailMessageQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _State
		Type: ProjectM.Replays.ClientReplayRecorderSystem/RecordingState
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _NextSnapshotTime
		Type: System.Double
		Offset in Defining Type: 0x78
		Has Default: False

	Field: ReplayHeader
		Type: ProjectM.Replays.ReplayHeaders/V1
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>HandleHailMessage_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>HandleHailMessage_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>RecordSnapshot_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>RecordSnapshot_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>RecordInputCommand_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>RecordInputCommand_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>RecordDataReceived_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>RecordDataReceived_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _SingletonEntityQuery_ClientReplayRecorderEnabled_3
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _SingletonEntityQuery_ClientReplayRecorderEnabled_4
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x118
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03328230
		Ram Offset 0x183329430
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03328270
		Ram Offset 0x183329470
		Virtual Method Slot: 6

	Method: StartRecording:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03328270
		Ram Offset 0x183329470
		Virtual Method Slot: 65535

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x033282D0
		Ram Offset 0x1833294d0
		Virtual Method Slot: 7

	Method: StopRecording:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03329410
		Ram Offset 0x18332a610
		Virtual Method Slot: 65535

	Method: RewriteReplayHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03329160
		Ram Offset 0x18332a360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replayHeader
			Type: ProjectM.Replays.ReplayHeaders/V1
			Default Value: 
	Method: CreateReplayFile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033271C0
		Ram Offset 0x1833283c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replayFolderFullPath
			Type: System.String
			Default Value: 
	Method: WriteInitialReplayHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0332A230
		Ram Offset 0x18332b430
		Virtual Method Slot: 65535

	Method: RemoveOldReplays:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03328B30
		Ram Offset 0x183329d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replayFolderFullPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: maxNumOfReplays
			Type: System.Int32
			Default Value: 
	Method: CloseStreams:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03327130
		Ram Offset 0x183328330
		Virtual Method Slot: 65535

	Method: SetTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03329280
		Ram Offset 0x18332a480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseTime
			Type: System.Double
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x033282E0
		Ram Offset 0x1833294e0
		Virtual Method Slot: 13

	Method: HandleHailMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03327790
		Ram Offset 0x183328990
		Virtual Method Slot: 65535

	Method: RecordSnapshot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03328990
		Ram Offset 0x183329b90
		Virtual Method Slot: 65535

	Method: RecordInputCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03328860
		Ram Offset 0x183329a60
		Virtual Method Slot: 65535

	Method: RecordDataReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03328710
		Ram Offset 0x183329910
		Virtual Method Slot: 65535

	Method: WriteEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0332A200
		Ram Offset 0x18332b400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventType
			Type: ProjectM.Replays.ClientReplayEventType
			Default Value: 
		Parameter 1:
			Name: data
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
	Method: WriteEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0332A0C0
		Ram Offset 0x18332b2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventType
			Type: ProjectM.Replays.ClientReplayEventType
			Default Value: 
		Parameter 1:
			Name: lengthBits
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: data
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <RecordSnapshot>b__27_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03329940
		Ram Offset 0x18332ab40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replaySnapshotEventBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Replays.ReplayStoreSnapshotEventBuffer>
			Default Value: 
		Parameter 1:
			Name: replayScreenshotBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Replays.ReplayScreenshotBuffer>
			Default Value: 
		Parameter 2:
			Name: replaySnapshotEvent
			Type: ProjectM.Replays.ReplayStoreSnapshotEvent
			Default Value: 
	Method: <RecordInputCommand>b__28_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033296E0
		Ram Offset 0x18332a8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: ProjectM.Network.LocalUser
			Default Value: 
	Method: <RecordDataReceived>b__29_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03329620
		Ram Offset 0x18332a820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packetBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.ReceivedPacketBuffer>
			Default Value: 
		Parameter 1:
			Name: receivedPacket
			Type: ProjectM.Network.ReceivedPacket
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x03327970
		Ram Offset 0x183328b70
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForHandleHailMessage_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x03329A70
		Ram Offset 0x18332ac70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRecordSnapshot_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x03329EF0
		Ram Offset 0x18332b0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRecordInputCommand_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x03329D90
		Ram Offset 0x18332af90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRecordDataReceived_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x03329C00
		Ram Offset 0x18332ae00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 