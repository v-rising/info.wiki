Type: ProjectM.NetworkedSubScenePrefabSpawning:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.NetworkedSubScenePrefabSpawning/DataAccessors

	Method: InstantiatePrefabAndNetworkedChildren:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D0D380
		Ram Offset 0x184d0df80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: spawnAccessors
			Type: ProjectM.NetworkedSubScenePrefabSpawning/DataAccessors
			Default Value: 
		Parameter 2:
			Name: prefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 4:
			Name: rotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 5:
			Name: team
			Type: ProjectM.Team
			Default Value: 
		Parameter 6:
			Name: setUserOwner
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: userOwner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 8:
			Name: hasStaticTransformIndex
			Type: System.Boolean
			Default Value: 
		Parameter 9:
			Name: staticTransformIndex
			Type: ProjectM.StaticTransformIndex
			Default Value: 
		Parameter 10:
			Name: inspectTargetData
			Type: System.Nullable`1<ProjectM.Gameplay.Script_InspectTarget_Data>
			Default Value: 