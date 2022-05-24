Type: ProjectM.AbilityBarUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: StartCast:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02BE0B60
		Ram Offset 0x182be1d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: groupEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: abilityEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: startCastedCounter
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 7:
			Name: abilityCastStartedEvent
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 8:
			Name: debugData
			Type: ProjectM.DebugData
			Default Value: 
	Method: Interrupt:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02BE03A0
		Ram Offset 0x182be15a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: abilityBar
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 2:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 4:
			Name: abilityCastInterruptedEvent
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: abilityCastEndedEvent
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: abilityPostCastEndedEvent
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: debugData
			Type: ProjectM.DebugData
			Default Value: 
	Method: Update:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02BE0E30
		Ram Offset 0x182be2030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilityGroup
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: abilityBar
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
		Parameter 3:
			Name: isCastingState
			Type: ProjectM.AbilityIsCastingState
			Default Value: 
		Parameter 4:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 5:
			Name: serverHasAcked
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: isClient
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: currentFrame
			Type: System.Int32
			Default Value: 
		Parameter 8:
			Name: castStartedCounter
			Type: System.Int32
			Default Value: 
		Parameter 9:
			Name: castCompletedCounter
			Type: System.Int32
			Default Value: 
		Parameter 10:
			Name: abilityCastFinishedEvent
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 11:
			Name: abilityCastEndedEvent
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 12:
			Name: abilityPostCastFinishedEvent
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 13:
			Name: abilityPostCastEndedEvent
			Type: Unity.Entities.Entity
			Default Value: 
	Method: EndCast:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02BE02C0
		Ram Offset 0x182be14c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilityGroup
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: abilityBar
			Type: ProjectM.AbilityBar_Shared
			Default Value: 
	Method: DestroyEvents:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02BE0190
		Ram Offset 0x182be1390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: removeAbilityCastStartedEventQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 2:
			Name: removeAbilityCastFinishedEventQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 3:
			Name: removeAbilityPostCastFinishedEventQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 4:
			Name: removeAbilityCastEndedEventQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 5:
			Name: removeAbilityPostCastEndedEventQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 6:
			Name: removeAbilityInterruptedEventQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 