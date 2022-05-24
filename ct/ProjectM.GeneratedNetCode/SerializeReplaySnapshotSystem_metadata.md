Type: ProjectM.Replays.SerializeReplaySnapshotSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob

	Static Field: _ScaleTextureMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _EncodeTextureMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _FinalizeMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CreateSnapshotQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _NetworkedComponentLookup
		Type: Unity.Collections.NativeHashMap`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _NetworkedComponentSet
		Type: Unity.Collections.NativeHashSet`1<System.Int32>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _NetworkedComponentToTypeIndexLookup
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _NetworkedComponentSizes
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _NetBufferData
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _NetBufferLengthBits
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _CurrentEventEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _ReceivePacketSystem
		Type: ProjectM.Network.ReceivePacketSystem
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03697620
		Ram Offset 0x183698820
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03697740
		Ram Offset 0x183698940
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03697C80
		Ram Offset 0x183698e80
		Virtual Method Slot: 7

	Method: GetNetworkedComponents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03696D10
		Ram Offset 0x183697f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: System.Collections.Generic.List`1<System.Type>
			Default Value: 
	Method: GetNetworkedComponentsExternal:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03696D00
		Ram Offset 0x183697f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: System.Collections.Generic.List`1<System.Type>
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03697D40
		Ram Offset 0x183698f40
		Virtual Method Slot: 13

	Method: HandleScreenshot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03697310
		Ram Offset 0x183698510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: texture
			Type: UnityEngine.Texture2D
			Default Value: 
	Method: ResizeTexture:
		Accessibility: Private
		Return Type: UnityEngine.Texture2D
		File Offset 0x03698C80
		Ram Offset 0x183699e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: texture
			Type: UnityEngine.Texture2D
			Default Value: 
		Parameter 1:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: y
			Type: System.Int32
			Default Value: 
	Method: PrintNetBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03698310
		Ram Offset 0x183699510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: SetupJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03698FE0
		Ram Offset 0x18369a1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobParams
			Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob/JobParams
			Default Value: 
	Method: RunWeakRefJob:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03698E30
		Ram Offset 0x18369a030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshotEntities
			Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: weakRefTracker
			Type: ProjectM.Network.WeakRefTracker
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03699840
		Ram Offset 0x18369aa40
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
