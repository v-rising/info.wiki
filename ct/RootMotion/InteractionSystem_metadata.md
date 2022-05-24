Type: RootMotion.FinalIK.InteractionSystem:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.InteractionSystem/InteractionDelegate
		RootMotion.FinalIK.InteractionSystem/InteractionEventDelegate

	Field: targetTag
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: fadeInTime
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: speed
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: resetToDefaultsSpeed
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: characterCollider
		Type: UnityEngine.Collider
		Offset in Defining Type: 0x30
		Has Default: False

	Field: FPSCamera
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: camRaycastLayers
		Type: UnityEngine.LayerMask
		Offset in Defining Type: 0x40
		Has Default: False

	Field: camRaycastDistance
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: <triggersInRange>k__BackingField
		Type: System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: inContact
		Type: System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: bestRangeIndexes
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: OnInteractionStart
		Type: RootMotion.FinalIK.InteractionSystem/InteractionDelegate
		Offset in Defining Type: 0x60
		Has Default: False

	Field: OnInteractionPause
		Type: RootMotion.FinalIK.InteractionSystem/InteractionDelegate
		Offset in Defining Type: 0x68
		Has Default: False

	Field: OnInteractionPickUp
		Type: RootMotion.FinalIK.InteractionSystem/InteractionDelegate
		Offset in Defining Type: 0x70
		Has Default: False

	Field: OnInteractionResume
		Type: RootMotion.FinalIK.InteractionSystem/InteractionDelegate
		Offset in Defining Type: 0x78
		Has Default: False

	Field: OnInteractionStop
		Type: RootMotion.FinalIK.InteractionSystem/InteractionDelegate
		Offset in Defining Type: 0x80
		Has Default: False

	Field: OnInteractionEvent
		Type: RootMotion.FinalIK.InteractionSystem/InteractionEventDelegate
		Offset in Defining Type: 0x88
		Has Default: False

	Field: raycastHit
		Type: UnityEngine.RaycastHit
		Offset in Defining Type: 0x90
		Has Default: False

	Field: fullBody
		Type: RootMotion.FinalIK.FullBodyBipedIK
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: lookAt
		Type: RootMotion.FinalIK.InteractionLookAt
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: interactionEffectors
		Type: RootMotion.FinalIK.InteractionEffector[]
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: initiated
		Type: System.Boolean
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: lastCollider
		Type: UnityEngine.Collider
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: c
		Type: UnityEngine.Collider
		Offset in Defining Type: 0xE8
		Has Default: False

	Method: OpenUserManual:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE7040
		Ram Offset 0x184fe8240
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE6F00
		Ram Offset 0x184fe8100
		Virtual Method Slot: 65535

	Method: OpenTutorial1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE6F40
		Ram Offset 0x184fe8140
		Virtual Method Slot: 65535

	Method: OpenTutorial2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE6F80
		Ram Offset 0x184fe8180
		Virtual Method Slot: 65535

	Method: OpenTutorial3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE6FC0
		Ram Offset 0x184fe81c0
		Virtual Method Slot: 65535

	Method: OpenTutorial4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE7000
		Ram Offset 0x184fe8200
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE7D20
		Ram Offset 0x184fe8f20
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE4B10
		Ram Offset 0x184fe5d10
		Virtual Method Slot: 65535

	Method: get_inInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE9840
		Ram Offset 0x184feaa40
		Virtual Method Slot: 65535

	Method: IsInInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE5A60
		Ram Offset 0x184fe6c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: IsPaused:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE5DD0
		Ram Offset 0x184fe6fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: IsPaused:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE5C90
		Ram Offset 0x184fe6e90
		Virtual Method Slot: 65535

	Method: IsInSync:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE5B50
		Ram Offset 0x184fe6d50
		Virtual Method Slot: 65535

	Method: StartInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE7450
		Ram Offset 0x184fe8650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
		Parameter 1:
			Name: interactionObject
			Type: RootMotion.FinalIK.InteractionObject
			Default Value: 
		Parameter 2:
			Name: interrupt
			Type: System.Boolean
			Default Value: 
	Method: PauseInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE7110
		Ram Offset 0x184fe8310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: ResumeInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE73A0
		Ram Offset 0x184fe85a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: StopInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE7C70
		Ram Offset 0x184fe8e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: PauseAll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE7080
		Ram Offset 0x184fe8280
		Virtual Method Slot: 65535

	Method: ResumeAll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE7310
		Ram Offset 0x184fe8510
		Virtual Method Slot: 65535

	Method: StopAll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE7BF0
		Ram Offset 0x184fe8df0
		Virtual Method Slot: 65535

	Method: GetInteractionObject:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionObject
		File Offset 0x04FE5610
		Ram Offset 0x184fe6810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: GetProgress:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04FE5830
		Ram Offset 0x184fe6a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: GetMinActiveProgress:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04FE56C0
		Ram Offset 0x184fe68c0
		Virtual Method Slot: 65535

	Method: TriggerInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE8830
		Ram Offset 0x184fe9a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: interrupt
			Type: System.Boolean
			Default Value: 
	Method: TriggerInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE8250
		Ram Offset 0x184fe9450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: interrupt
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: interactionObject
			Type: RootMotion.FinalIK.InteractionObject
			Default Value: 
	Method: TriggerInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE84D0
		Ram Offset 0x184fe96d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: interrupt
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: interactionTarget
			Type: RootMotion.FinalIK.InteractionTarget
			Default Value: 
	Method: GetClosestInteractionRange:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionTrigger/Range
		File Offset 0x04FE50A0
		Ram Offset 0x184fe62a0
		Virtual Method Slot: 65535

	Method: GetClosestInteractionObjectInRange:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionObject
		File Offset 0x04FE4EF0
		Ram Offset 0x184fe60f0
		Virtual Method Slot: 65535

	Method: GetClosestInteractionTargetInRange:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionTarget
		File Offset 0x04FE51A0
		Ram Offset 0x184fe63a0
		Virtual Method Slot: 65535

	Method: GetClosestInteractionObjectsInRange:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionObject[]
		File Offset 0x04FE4F40
		Ram Offset 0x184fe6140
		Virtual Method Slot: 65535

	Method: GetClosestInteractionTargetsInRange:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionTarget[]
		File Offset 0x04FE5240
		Ram Offset 0x184fe6440
		Virtual Method Slot: 65535

	Method: TriggerEffectorsReady:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE7D60
		Ram Offset 0x184fe8f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetTriggerRange:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionTrigger/Range
		File Offset 0x04FE58E0
		Ram Offset 0x184fe6ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetClosestTriggerIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04FE53F0
		Ram Offset 0x184fe65f0
		Virtual Method Slot: 65535

	Method: get_ik:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FullBodyBipedIK
		File Offset 0x00C862D0
		Ram Offset 0x180c874d0
		Virtual Method Slot: 65535

	Method: set_ik:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C85D30
		Ram Offset 0x180c86f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: RootMotion.FinalIK.FullBodyBipedIK
			Default Value: 
	Method: get_triggersInRange:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger>
		File Offset 0x00C71F10
		Ram Offset 0x180c73110
		Virtual Method Slot: 65535

	Method: set_triggersInRange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81B90
		Ram Offset 0x180c82d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger>
			Default Value: 
	Method: Start:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE7580
		Ram Offset 0x184fe8780
		Virtual Method Slot: 65535

	Method: InteractionPause:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE5A20
		Ram Offset 0x184fe6c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
		Parameter 1:
			Name: interactionObject
			Type: RootMotion.FinalIK.InteractionObject
			Default Value: 
	Method: InteractionResume:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE5A40
		Ram Offset 0x184fe6c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
		Parameter 1:
			Name: interactionObject
			Type: RootMotion.FinalIK.InteractionObject
			Default Value: 
	Method: InteractionStop:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE5A40
		Ram Offset 0x184fe6c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
		Parameter 1:
			Name: interactionObject
			Type: RootMotion.FinalIK.InteractionObject
			Default Value: 
	Method: LookAtInteraction:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE5FB0
		Ram Offset 0x184fe71b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
		Parameter 1:
			Name: interactionObject
			Type: RootMotion.FinalIK.InteractionObject
			Default Value: 
	Method: OnTriggerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE6CE0
		Ram Offset 0x184fe7ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: UnityEngine.Collider
			Default Value: 
	Method: OnTriggerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE6E00
		Ram Offset 0x184fe8000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: UnityEngine.Collider
			Default Value: 
	Method: ContactIsInRange:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04FE4B50
		Ram Offset 0x184fe5d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: bestRangeIndex
			Type: System.Int32
			Default Value: 
	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE6660
		Ram Offset 0x184fe7860
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE8EC0
		Ram Offset 0x184fea0c0
		Virtual Method Slot: 65535

	Method: Raycasting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE71C0
		Ram Offset 0x184fe83c0
		Virtual Method Slot: 65535

	Method: UpdateTriggerEventBroadcasting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE8BC0
		Ram Offset 0x184fe9dc0
		Virtual Method Slot: 65535

	Method: UpdateEffectors:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE8A50
		Ram Offset 0x184fe9c50
		Virtual Method Slot: 65535

	Method: OnPreFBBIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE69E0
		Ram Offset 0x184fe7be0
		Virtual Method Slot: 65535

	Method: OnPostFBBIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE6830
		Ram Offset 0x184fe7a30
		Virtual Method Slot: 65535

	Method: OnFixTransforms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE6780
		Ram Offset 0x184fe7980
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE61F0
		Ram Offset 0x184fe73f0
		Virtual Method Slot: 65535

	Method: IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04FE5EC0
		Ram Offset 0x184fe70c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: log
			Type: System.Boolean
			Default Value: 
	Method: TriggerIndexIsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04FE8120
		Ram Offset 0x184fe9320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE9290
		Ram Offset 0x184fea490
		Virtual Method Slot: 65535
