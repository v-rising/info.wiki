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
		File Offset 0x01BA36C0
		Ram Offset 0x181ba42c0
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BA37E0
		Ram Offset 0x181ba43e0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BA3D20
		Ram Offset 0x181ba4920
		Virtual Method Slot: 7

	Method: GetNetworkedComponents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BA2DB0
		Ram Offset 0x181ba39b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: System.Collections.Generic.List`1<System.Type>
			Default Value: 
	Method: GetNetworkedComponentsExternal:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BA2DA0
		Ram Offset 0x181ba39a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: types
			Type: System.Collections.Generic.List`1<System.Type>
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BA3DE0
		Ram Offset 0x181ba49e0
		Virtual Method Slot: 13

	Method: HandleScreenshot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BA33B0
		Ram Offset 0x181ba3fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: texture
			Type: UnityEngine.Texture2D
			Default Value: 
	Method: ResizeTexture:
		Accessibility: Private
		Return Type: UnityEngine.Texture2D
		File Offset 0x01BA4D20
		Ram Offset 0x181ba5920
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
		File Offset 0x01BA43B0
		Ram Offset 0x181ba4fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: SetupJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BA5080
		Ram Offset 0x181ba5c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobParams
			Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob/JobParams
			Default Value: 
	Method: RunWeakRefJob:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BA4ED0
		Ram Offset 0x181ba5ad0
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BA58E0
		Ram Offset 0x181ba64e0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
