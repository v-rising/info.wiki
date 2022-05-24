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
		File Offset 0x03871350
		Ram Offset 0x183871f50
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03871210
		Ram Offset 0x183871e10
		Virtual Method Slot: 65535

	Method: OpenTutorial1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03871250
		Ram Offset 0x183871e50
		Virtual Method Slot: 65535

	Method: OpenTutorial2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03871290
		Ram Offset 0x183871e90
		Virtual Method Slot: 65535

	Method: OpenTutorial3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x038712D0
		Ram Offset 0x183871ed0
		Virtual Method Slot: 65535

	Method: OpenTutorial4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03871310
		Ram Offset 0x183871f10
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03872030
		Ram Offset 0x183872c30
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386EE20
		Ram Offset 0x18386fa20
		Virtual Method Slot: 65535

	Method: get_inInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03873B50
		Ram Offset 0x183874750
		Virtual Method Slot: 65535

	Method: IsInInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386FD70
		Ram Offset 0x183870970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: IsPaused:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x038700E0
		Ram Offset 0x183870ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: IsPaused:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386FFA0
		Ram Offset 0x183870ba0
		Virtual Method Slot: 65535

	Method: IsInSync:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386FE60
		Ram Offset 0x183870a60
		Virtual Method Slot: 65535

	Method: StartInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03871760
		Ram Offset 0x183872360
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
		File Offset 0x03871420
		Ram Offset 0x183872020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: ResumeInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x038716B0
		Ram Offset 0x1838722b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: StopInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03871F80
		Ram Offset 0x183872b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: PauseAll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03871390
		Ram Offset 0x183871f90
		Virtual Method Slot: 65535

	Method: ResumeAll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03871620
		Ram Offset 0x183872220
		Virtual Method Slot: 65535

	Method: StopAll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03871F00
		Ram Offset 0x183872b00
		Virtual Method Slot: 65535

	Method: GetInteractionObject:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionObject
		File Offset 0x0386F920
		Ram Offset 0x183870520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: GetProgress:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0386FB40
		Ram Offset 0x183870740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: GetMinActiveProgress:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0386F9D0
		Ram Offset 0x1838705d0
		Virtual Method Slot: 65535

	Method: TriggerInteraction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03872B40
		Ram Offset 0x183873740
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
		File Offset 0x03872560
		Ram Offset 0x183873160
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
		File Offset 0x038727E0
		Ram Offset 0x1838733e0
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
		File Offset 0x0386F3B0
		Ram Offset 0x18386ffb0
		Virtual Method Slot: 65535

	Method: GetClosestInteractionObjectInRange:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionObject
		File Offset 0x0386F200
		Ram Offset 0x18386fe00
		Virtual Method Slot: 65535

	Method: GetClosestInteractionTargetInRange:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionTarget
		File Offset 0x0386F4B0
		Ram Offset 0x1838700b0
		Virtual Method Slot: 65535

	Method: GetClosestInteractionObjectsInRange:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionObject[]
		File Offset 0x0386F250
		Ram Offset 0x18386fe50
		Virtual Method Slot: 65535

	Method: GetClosestInteractionTargetsInRange:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionTarget[]
		File Offset 0x0386F550
		Ram Offset 0x183870150
		Virtual Method Slot: 65535

	Method: TriggerEffectorsReady:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03872070
		Ram Offset 0x183872c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetTriggerRange:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionTrigger/Range
		File Offset 0x0386FBF0
		Ram Offset 0x1838707f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetClosestTriggerIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0386F700
		Ram Offset 0x183870300
		Virtual Method Slot: 65535

	Method: get_ik:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FullBodyBipedIK
		File Offset 0x00CD07B0
		Ram Offset 0x180cd13b0
		Virtual Method Slot: 65535

	Method: set_ik:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018BB2E0
		Ram Offset 0x1818bbee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: RootMotion.FinalIK.FullBodyBipedIK
			Default Value: 
	Method: get_triggersInRange:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger>
		File Offset 0x007C9620
		Ram Offset 0x1807ca220
		Virtual Method Slot: 65535

	Method: set_triggersInRange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0087E8E0
		Ram Offset 0x18087f4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<RootMotion.FinalIK.InteractionTrigger>
			Default Value: 
	Method: Start:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03871890
		Ram Offset 0x183872490
		Virtual Method Slot: 65535

	Method: InteractionPause:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386FD30
		Ram Offset 0x183870930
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
		File Offset 0x0386FD50
		Ram Offset 0x183870950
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
		File Offset 0x0386FD50
		Ram Offset 0x183870950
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
		File Offset 0x038702C0
		Ram Offset 0x183870ec0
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
		File Offset 0x03870FF0
		Ram Offset 0x183871bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: UnityEngine.Collider
			Default Value: 
	Method: OnTriggerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03871110
		Ram Offset 0x183871d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: UnityEngine.Collider
			Default Value: 
	Method: ContactIsInRange:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0386EE60
		Ram Offset 0x18386fa60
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
		File Offset 0x03870970
		Ram Offset 0x183871570
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x038731D0
		Ram Offset 0x183873dd0
		Virtual Method Slot: 65535

	Method: Raycasting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x038714D0
		Ram Offset 0x1838720d0
		Virtual Method Slot: 65535

	Method: UpdateTriggerEventBroadcasting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03872ED0
		Ram Offset 0x183873ad0
		Virtual Method Slot: 65535

	Method: UpdateEffectors:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03872D60
		Ram Offset 0x183873960
		Virtual Method Slot: 65535

	Method: OnPreFBBIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03870CF0
		Ram Offset 0x1838718f0
		Virtual Method Slot: 65535

	Method: OnPostFBBIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03870B40
		Ram Offset 0x183871740
		Virtual Method Slot: 65535

	Method: OnFixTransforms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03870A90
		Ram Offset 0x183871690
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03870500
		Ram Offset 0x183871100
		Virtual Method Slot: 65535

	Method: IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x038701D0
		Ram Offset 0x183870dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: log
			Type: System.Boolean
			Default Value: 
	Method: TriggerIndexIsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03872430
		Ram Offset 0x183873030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x038735A0
		Ram Offset 0x1838741a0
		Virtual Method Slot: 65535
