Type: ProjectM.Network.UpdateSnapshotsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
		ProjectM.Network.UpdateSnapshotsSystem/ChunkCommand
		ProjectM.Network.UpdateSnapshotsSystem/ComponentCommand
		ProjectM.Network.UpdateSnapshotsSystem/GeneratedNetworkedComponent
		ProjectM.Network.UpdateSnapshotsSystem/NetworkedComponentInSnapshot
		ProjectM.Network.UpdateSnapshotsSystem/NetworkedComponentInfo
		ProjectM.Network.UpdateSnapshotsSystem/CreateComponentCommandsJob
		ProjectM.Network.UpdateSnapshotsSystem/CreateChunkCommandsJob
		ProjectM.Network.UpdateSnapshotsSystem/ComponentLogging

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetworkedComponents
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.UpdateSnapshotsSystem/NetworkedComponentInfo>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ComponentCommandBuffer
		Type: Unity.Collections.NativeList`1<ProjectM.Network.UpdateSnapshotsSystem/ComponentCommand>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ChunkCommandBuffer
		Type: Unity.Collections.NativeList`1<ProjectM.Network.UpdateSnapshotsSystem/ChunkCommand>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _NetworkSnapshotTypeLookup
		Type: ProjectM.SharedComponentAccessManager`1<ProjectM.Network.NetworkSnapshotType>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x60
		Has Default: False

	Method: ValidateEstimatedSize:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: estimatedSize
			Type: System.Int32
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00477310
		Ram Offset 0x180477f10
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00477650
		Ram Offset 0x180478250
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00477710
		Ram Offset 0x180478310
		Virtual Method Slot: 13

	Method: GetChunkCount:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00446660
		Ram Offset 0x180447260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentCommandArray
			Type: Unity.Collections.NativeArray`1<ProjectM.Network.UpdateSnapshotsSystem/ComponentCommand>
			Default Value: 
		Parameter 1:
			Name: chunkIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: currentIndex
			Type: System.Int32
			Default Value: 
	Method: GetAllNetworkedComponents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x004439C0
		Ram Offset 0x1804445c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkedComponents
			Type: Unity.Collections.NativeList`1<ProjectM.Network.UpdateSnapshotsSystem/NetworkedComponentInfo>
			Default Value: 
	Method: RegisterReadWriteDependencies:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00477CF0
		Ram Offset 0x1804788f0
		Virtual Method Slot: 65535

	Method: ValidateAllNetworkedComponents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00479F60
		Ram Offset 0x18047ab60
		Virtual Method Slot: 65535

	Method: GetComponentsForNetworkArchetype:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00446700
		Ram Offset 0x180447300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkArchetype
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
		Parameter 1:
			Name: networkedComponents
			Type: Unity.Collections.NativeList`1<ProjectM.Network.UpdateSnapshotsSystem/GeneratedNetworkedComponent>
			Default Value: 
	Method: GetNetworkedComponentsForArchetype:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x004762C0
		Ram Offset 0x180476ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: Unity.Entities.ArchetypeChunk
			Default Value: 
		Parameter 1:
			Name: networkedComponents
			Type: Unity.Collections.NativeArray`1<ProjectM.Network.UpdateSnapshotsSystem/NetworkedComponentInfo>
			Default Value: 
		Parameter 2:
			Name: generatedNetworkedComponents
			Type: Unity.Collections.NativeList`1<ProjectM.Network.UpdateSnapshotsSystem/GeneratedNetworkedComponent>
			Default Value: 
		Parameter 3:
			Name: networkedComponentsInSnapshots
			Type: Unity.Collections.NativeList`1<ProjectM.Network.UpdateSnapshotsSystem/NetworkedComponentInSnapshot>
			Default Value: 
		Parameter 4:
			Name: networkSnapshotType
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
	Method: LogChunkCommands:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00476580
		Ram Offset 0x180477180
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
