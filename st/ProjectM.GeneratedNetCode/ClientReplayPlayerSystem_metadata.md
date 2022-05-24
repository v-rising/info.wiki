Type: ProjectM.Replays.ClientReplayPlayerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Replays.ClientReplayPlayerSystem/EventData
		ProjectM.Replays.ClientReplayPlayerSystem/<>c

	Field: _FilePath
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Events
		Type: ProjectM.Replays.ClientReplayPlayerSystem/EventData[]
		Offset in Defining Type: 0x218
		Has Default: False

	Field: _InputEvents
		Type: ProjectM.Replays.ClientReplayPlayerSystem/EventData[]
		Offset in Defining Type: 0x220
		Has Default: False

	Field: _Snapshots
		Type: ProjectM.Replays.ReplayHeaders/V1/Snapshot[]
		Offset in Defining Type: 0x228
		Has Default: False

	Field: _EventIndex
		Type: System.Int32
		Offset in Defining Type: 0x230
		Has Default: False

	Field: _InputEventIndex
		Type: System.Int32
		Offset in Defining Type: 0x234
		Has Default: False

	Field: _StartBaseTime
		Type: System.Double
		Offset in Defining Type: 0x238
		Has Default: False

	Field: _ReplayLength
		Type: System.Double
		Offset in Defining Type: 0x240
		Has Default: False

	Field: _Timer
		Type: System.Double
		Offset in Defining Type: 0x248
		Has Default: False

	Field: _IsPlayingReplay
		Type: System.Boolean
		Offset in Defining Type: 0x250
		Has Default: False

	Field: _IsReplayLoaded
		Type: System.Boolean
		Offset in Defining Type: 0x251
		Has Default: False

	Field: _IsGameDataLoaded
		Type: System.Boolean
		Offset in Defining Type: 0x252
		Has Default: False

	Field: _ReplayHeader
		Type: ProjectM.Replays.ReplayHeaders/V1
		Offset in Defining Type: 0x258
		Has Default: False

	Field: _PacketPrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x280
		Has Default: False

	Field: _LastTime
		Type: System.Double
		Offset in Defining Type: 0x288
		Has Default: False

	Field: _PartialInputCommand
		Type: ProjectM.Network.InputCommandBufferElement
		Offset in Defining Type: 0x290
		Has Default: False

	Field: _ReplayJumpToSnapshotEvent
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x3C0
		Has Default: False

	Field: _HasPerformedSnapshotJump
		Type: System.Boolean
		Offset in Defining Type: 0x3D0
		Has Default: False

	Field: _ReplayHUDSystem
		Type: ProjectM.UI.ReplayHUDSystem
		Offset in Defining Type: 0x3D8
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x3E0
		Has Default: False

	Field: _CurrentFrame
		Type: System.Int32
		Offset in Defining Type: 0x3F0
		Has Default: False

	Field: _SingletonEntityQuery_ClientReplayPlayerEnabled_0
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x3F8
		Has Default: False

	Field: _SingletonEntityQuery_ClientReplayPlayerEnabled_1
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x408
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_2
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x418
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012F12D0
		Ram Offset 0x1812f1ed0
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012F1410
		Ram Offset 0x1812f2010
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012F1680
		Ram Offset 0x1812f2280
		Virtual Method Slot: 7

	Method: PlayReplay:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F2BB0
		Ram Offset 0x1812f37b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filePath
			Type: Unity.Collections.FixedString512
			Default Value: 
	Method: PlayReplayFile:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012F1AD0
		Ram Offset 0x1812f26d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replayFullPath
			Type: System.String
			Default Value: 
	Method: SetReplayTime:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F3870
		Ram Offset 0x1812f4470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newTime
			Type: System.Double
			Default Value: 
	Method: InitializePlayback:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x012F1010
		Ram Offset 0x1812f1c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replayHeader
			Type: ProjectM.Replays.ReplayHeaders/V1
			Default Value: 
	Method: ReadEvent:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x012F2CE0
		Ram Offset 0x1812f38e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replayReader
			Type: System.IO.BinaryReader
			Default Value: 
		Parameter 1:
			Name: length
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: eventData
			Type: ProjectM.Replays.ClientReplayPlayerSystem/EventData
			Default Value: 
	Method: GetFullReplayPath:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x012F0620
		Ram Offset 0x1812f1220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replayFolder
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: replayFileName
			Type: System.String
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012F1720
		Ram Offset 0x1812f2320
		Virtual Method Slot: 13

	Method: HandleJumpToSnapshot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F08F0
		Ram Offset 0x1812f14f0
		Virtual Method Slot: 65535

	Method: ReadEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F2E80
		Ram Offset 0x1812f3a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Double
			Default Value: 
	Method: ReachedEndOfReplay:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F2C70
		Ram Offset 0x1812f3870
		Virtual Method Slot: 65535

	Method: DeserializeReplaySnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012EF950
		Ram Offset 0x1812f0550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x012F1140
		Ram Offset 0x1812f1d40
		Virtual Method Slot: 4
