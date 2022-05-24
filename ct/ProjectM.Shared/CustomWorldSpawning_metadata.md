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
		File Offset 0x02D2EC20
		Ram Offset 0x182d2fe20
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
		File Offset 0x02D2DAB0
		Ram Offset 0x182d2ecb0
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
		File Offset 0x02D2D950
		Ram Offset 0x182d2eb50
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
		File Offset 0x02D2D390
		Ram Offset 0x182d2e590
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
		File Offset 0x02D2E950
		Ram Offset 0x182d2fb50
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
		File Offset 0x02D2CF70
		Ram Offset 0x182d2e170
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
		File Offset 0x02D2E3A0
		Ram Offset 0x182d2f5a0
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
		File Offset 0x02D2DBF0
		Ram Offset 0x182d2edf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldType
			Type: ProjectM.WorldType
			Default Value: 
	Method: SetupWorldWithCustomRootGroups:
		Accessibility: Public
		Return Type: ProjectM.CustomWorld
		File Offset 0x02D2E590
		Ram Offset 0x182d2f790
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
		File Offset 0x02D2BFF0
		Ram Offset 0x182d2d1f0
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
		File Offset 0x026BB670
		Ram Offset 0x1826bc870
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
		File Offset 0x02D2CD70
		Ram Offset 0x182d2df70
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
		File Offset 0x02D2DF10
		Ram Offset 0x182d2f110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemType
			Type: System.Type
			Default Value: 
	Method: SetupCoreGroupAndBarriers:
		Accessibility: Private
		Return Type: Unity.Entities.ComponentSystemGroup
		File Offset 0x02D2E210
		Ram Offset 0x182d2f410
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
		File Offset 0x02D2EF20
		Ram Offset 0x182d30120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: realGroup
			Type: Unity.Entities.ComponentSystemGroup
			Default Value: 
		Parameter 1:
			Name: customWorld
			Type: ProjectM.CustomWorld
			Default Value: 