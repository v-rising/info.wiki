Type: ProjectM.CustomWorldSpawning:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.CustomWorldSpawning/ReservedEntityIndex
		ProjectM.CustomWorldSpawning/CoreSystemGroups
		ProjectM.CustomWorldSpawning/<>c__DisplayClass5_0
		ProjectM.CustomWorldSpawning/<>c

	Method: SpawnAndSetupBasicWorld:
		Accessibility: Public
		Return Type: Unity.Entities.World
		File Offset 0x013CDFA0
		Ram Offset 0x1813ceba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
		Parameter 1:
			Name: customName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: registerUpdateAndRenderInPlayerLoop
			Type: System.Boolean
			Default Value: True
	Method: FilterSystemsForWorldType:
		Accessibility: Public
		Return Type: System.Collections.Generic.HashSet`1<System.Type>
		File Offset 0x013CCE30
		Ram Offset 0x1813cda30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
		Parameter 1:
			Name: systems
			Type: System.Collections.Generic.IEnumerable`1<System.Type>
			Default Value: 
		Parameter 2:
			Name: applicationType
			Type: System.Nullable`1<ProjectM.ApplicationType>
			Default Value: 
	Method: FilterSystemsForWorldType:
		Accessibility: Public
		Return Type: System.Collections.Generic.HashSet`1<System.Type>
		File Offset 0x013CCCD0
		Ram Offset 0x1813cd8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
		Parameter 1:
			Name: systems
			Type: System.Collections.Generic.IEnumerable`1<System.Type>
			Default Value: 
		Parameter 2:
			Name: includeInitializationSystemGroup
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: includeSimulationSystemGroup
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: includePresentationSystemGroup
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: applicationType
			Type: System.Nullable`1<ProjectM.ApplicationType>
			Default Value: 
	Method: FilterSystemsForWorldType:
		Accessibility: Public
		Return Type: System.Collections.Generic.HashSet`1<System.Type>
		File Offset 0x013CC710
		Ram Offset 0x1813cd310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
		Parameter 1:
			Name: systems
			Type: System.Collections.Generic.IEnumerable`1<System.Type>
			Default Value: 
		Parameter 2:
			Name: initializationSystemGroupType
			Type: System.Type
			Default Value: 
		Parameter 3:
			Name: simulationSystemGroupType
			Type: System.Type
			Default Value: 
		Parameter 4:
			Name: presentationSystemGroupType
			Type: System.Type
			Default Value: 
		Parameter 5:
			Name: applicationType
			Type: System.Nullable`1<ProjectM.ApplicationType>
			Default Value: 
	Method: ShouldSpawnInWorld:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013CDCD0
		Ram Offset 0x1813ce8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
		Parameter 2:
			Name: application
			Type: ProjectM.ApplicationType
			Default Value: 
		Parameter 3:
			Name: requireExplicitSpawnInWorldAttribute
			Type: System.Boolean
			Default Value: True
	Method: DoesAnyRootGroupExist:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x013CC2F0
		Ram Offset 0x1813ccef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: initializationSystemGroupType
			Type: System.Type
			Default Value: 
		Parameter 2:
			Name: simulationSystemGroupType
			Type: System.Type
			Default Value: 
		Parameter 3:
			Name: presentationSystemGroupType
			Type: System.Type
			Default Value: 
	Method: SetupWorldWithCustomRootGroups:
		Accessibility: Public
		Return Type: ProjectM.CustomWorld
		File Offset 0x013CD720
		Ram Offset 0x1813ce320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: parentTickerWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 2:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
		Parameter 3:
			Name: initializationSystemGroupType
			Type: System.Type
			Default Value: 
		Parameter 4:
			Name: simulationSystemGroupType
			Type: System.Type
			Default Value: 
		Parameter 5:
			Name: presentationSystemGroupType
			Type: System.Type
			Default Value: 
	Method: GetWorldTypeConfig:
		Accessibility: Public
		Return Type: ProjectM.WorldTypeConfig
		File Offset 0x013CCF70
		Ram Offset 0x1813cdb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
	Method: SetupWorldWithCustomRootGroups:
		Accessibility: Public
		Return Type: ProjectM.CustomWorld
		File Offset 0x013CD910
		Ram Offset 0x1813ce510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: parentTickerWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 2:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
		Parameter 3:
			Name: allSystems
			Type: System.Collections.Generic.IEnumerable`1<System.Type>
			Default Value: 
		Parameter 4:
			Name: initializationSystemGroupType
			Type: System.Type
			Default Value: 
		Parameter 5:
			Name: simulationSystemGroupType
			Type: System.Type
			Default Value: 
		Parameter 6:
			Name: presentationSystemGroupType
			Type: System.Type
			Default Value: 
	Method: AddSystemsToWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013CB370
		Ram Offset 0x1813cbf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
		Parameter 2:
			Name: systemTypes
			Type: System.Type[]
			Default Value: 
		Parameter 3:
			Name: initializationSystemGroupType
			Type: System.Type
			Default Value: 
		Parameter 4:
			Name: simulationSystemGroupType
			Type: System.Type
			Default Value: 
		Parameter 5:
			Name: presentationSystemGroupType
			Type: System.Type
			Default Value: 
		Parameter 6:
			Name: customWorld
			Type: ProjectM.CustomWorld
			Default Value: 
	Method: AddSystemToGroups:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F47300
		Ram Offset 0x180f47f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: coreSystemGroups
			Type: ProjectM.CustomWorldSpawning/CoreSystemGroups
			Default Value: 
		Parameter 2:
			Name: systemType
			Type: System.Type
			Default Value: 
		Parameter 3:
			Name: system
			Type: T
			Default Value: 
		Parameter 4:
			Name: addToGroup
			Type: System.Action`2<T, Unity.Entities.ComponentSystemGroup>
			Default Value: 
	Method: DoCustomSystemHandling:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x013CC0F0
		Ram Offset 0x1813cccf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
		Parameter 2:
			Name: systemType
			Type: System.Type
			Default Value: 
		Parameter 3:
			Name: system
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: IsRootGroupOrRootBarrier:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x013CD290
		Ram Offset 0x1813cde90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemType
			Type: System.Type
			Default Value: 
	Method: SetupCoreGroupAndBarriers:
		Accessibility: Private
		Return Type: Unity.Entities.ComponentSystemGroup
		File Offset 0x013CD590
		Ram Offset 0x1813ce190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: coreGroupType
			Type: System.Type
			Default Value: 
		Parameter 2:
			Name: beginBarrierType
			Type: System.Type
			Default Value: 
		Parameter 3:
			Name: endBarrierType
			Type: System.Type
			Default Value: 
	Method: TrySetupTicking:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013CE2A0
		Ram Offset 0x1813ceea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: realGroup
			Type: Unity.Entities.ComponentSystemGroup
			Default Value: 
		Parameter 1:
			Name: customWorld
			Type: ProjectM.CustomWorld
			Default Value: 