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
		File Offset 0x012F4B60
		Ram Offset 0x1812f5760
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012F4BA0
		Ram Offset 0x1812f57a0
		Virtual Method Slot: 6

	Method: StartRecording:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F4BA0
		Ram Offset 0x1812f57a0
		Virtual Method Slot: 65535

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012F4C00
		Ram Offset 0x1812f5800
		Virtual Method Slot: 7

	Method: StopRecording:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F5D40
		Ram Offset 0x1812f6940
		Virtual Method Slot: 65535

	Method: RewriteReplayHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F5A90
		Ram Offset 0x1812f6690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replayHeader
			Type: ProjectM.Replays.ReplayHeaders/V1
			Default Value: 
	Method: CreateReplayFile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F3AF0
		Ram Offset 0x1812f46f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replayFolderFullPath
			Type: System.String
			Default Value: 
	Method: WriteInitialReplayHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F6B60
		Ram Offset 0x1812f7760
		Virtual Method Slot: 65535

	Method: RemoveOldReplays:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F5460
		Ram Offset 0x1812f6060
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
		File Offset 0x012F3A60
		Ram Offset 0x1812f4660
		Virtual Method Slot: 65535

	Method: SetTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012F5BB0
		Ram Offset 0x1812f67b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseTime
			Type: System.Double
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012F4C10
		Ram Offset 0x1812f5810
		Virtual Method Slot: 13

	Method: HandleHailMessage:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F40C0
		Ram Offset 0x1812f4cc0
		Virtual Method Slot: 65535

	Method: RecordSnapshot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F52C0
		Ram Offset 0x1812f5ec0
		Virtual Method Slot: 65535

	Method: RecordInputCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F5190
		Ram Offset 0x1812f5d90
		Virtual Method Slot: 65535

	Method: RecordDataReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F5040
		Ram Offset 0x1812f5c40
		Virtual Method Slot: 65535

	Method: WriteEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F6B30
		Ram Offset 0x1812f7730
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
		File Offset 0x012F69F0
		Ram Offset 0x1812f75f0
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <RecordSnapshot>b__27_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F6270
		Ram Offset 0x1812f6e70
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
		File Offset 0x012F6010
		Ram Offset 0x1812f6c10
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
		File Offset 0x012F5F50
		Ram Offset 0x1812f6b50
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
		File Offset 0x012F42A0
		Ram Offset 0x1812f4ea0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForHandleHailMessage_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x012F63A0
		Ram Offset 0x1812f6fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRecordSnapshot_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x012F6820
		Ram Offset 0x1812f7420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRecordInputCommand_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x012F66C0
		Ram Offset 0x1812f72c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRecordDataReceived_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x012F6530
		Ram Offset 0x1812f7130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 