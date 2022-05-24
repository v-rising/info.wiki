Type: RootMotion.FinalIK.InteractionObject:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.InteractionObject/InteractionEvent
		RootMotion.FinalIK.InteractionObject/Message
		RootMotion.FinalIK.InteractionObject/AnimatorEvent
		RootMotion.FinalIK.InteractionObject/WeightCurve
		RootMotion.FinalIK.InteractionObject/Multiplier

	Field: otherLookAtTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: otherTargetsRoot
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: positionOffsetSpace
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: weightCurves
		Type: RootMotion.FinalIK.InteractionObject/WeightCurve[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: multipliers
		Type: RootMotion.FinalIK.InteractionObject/Multiplier[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: events
		Type: RootMotion.FinalIK.InteractionObject/InteractionEvent[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <length>k__BackingField
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <lastUsedInteractionSystem>k__BackingField
		Type: RootMotion.FinalIK.InteractionSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: targets
		Type: RootMotion.FinalIK.InteractionTarget[]
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OpenUserManual:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE4920
		Ram Offset 0x184fe5b20
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE47E0
		Ram Offset 0x184fe59e0
		Virtual Method Slot: 65535

	Method: OpenTutorial1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE4820
		Ram Offset 0x184fe5a20
		Virtual Method Slot: 65535

	Method: OpenTutorial2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE4860
		Ram Offset 0x184fe5a60
		Virtual Method Slot: 65535

	Method: OpenTutorial3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE48A0
		Ram Offset 0x184fe5aa0
		Virtual Method Slot: 65535

	Method: OpenTutorial4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE48E0
		Ram Offset 0x184fe5ae0
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE4970
		Ram Offset 0x184fe5b70
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE3060
		Ram Offset 0x184fe4260
		Virtual Method Slot: 65535

	Method: get_length:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B0DEF0
		Ram Offset 0x182b0f0f0
		Virtual Method Slot: 65535

	Method: set_length:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02EF7640
		Ram Offset 0x182ef8840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_lastUsedInteractionSystem:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionSystem
		File Offset 0x00C74560
		Ram Offset 0x180c75760
		Virtual Method Slot: 65535

	Method: set_lastUsedInteractionSystem:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81F90
		Ram Offset 0x180c83190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: RootMotion.FinalIK.InteractionSystem
			Default Value: 
	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE4520
		Ram Offset 0x184fe5720
		Virtual Method Slot: 65535

	Method: get_lookAtTarget:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x04FE4A10
		Ram Offset 0x184fe5c10
		Virtual Method Slot: 65535

	Method: GetTarget:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionTarget
		File Offset 0x04FE3DE0
		Ram Offset 0x184fe4fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
		Parameter 1:
			Name: interactionSystem
			Type: RootMotion.FinalIK.InteractionSystem
			Default Value: 
	Method: CurveUsed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04FE3CB0
		Ram Offset 0x184fe4eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: RootMotion.FinalIK.InteractionObject/WeightCurve/Type
			Default Value: 
	Method: GetTargets:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionTarget[]
		File Offset 0x00C71F20
		Ram Offset 0x180c73120
		Virtual Method Slot: 65535

	Method: GetTarget:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x04FE4000
		Ram Offset 0x184fe5200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
		Parameter 1:
			Name: tag
			Type: System.String
			Default Value: 
	Method: OnStartInteraction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81F90
		Ram Offset 0x180c83190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: interactionSystem
			Type: RootMotion.FinalIK.InteractionSystem
			Default Value: 
	Method: Apply:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE30A0
		Ram Offset 0x184fe42a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBodyBiped
			Default Value: 
		Parameter 1:
			Name: effector
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
		Parameter 2:
			Name: target
			Type: RootMotion.FinalIK.InteractionTarget
			Default Value: 
		Parameter 3:
			Name: timer
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: GetValue:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04FE41D0
		Ram Offset 0x184fe53d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weightCurveType
			Type: RootMotion.FinalIK.InteractionObject/WeightCurve/Type
			Default Value: 
		Parameter 1:
			Name: target
			Type: RootMotion.FinalIK.InteractionTarget
			Default Value: 
		Parameter 2:
			Name: timer
			Type: System.Single
			Default Value: 
	Method: get_targetsRoot:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x04FE4A90
		Ram Offset 0x184fe5c90
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE4960
		Ram Offset 0x184fe5b60
		Virtual Method Slot: 65535

	Method: Apply:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FE3660
		Ram Offset 0x184fe4860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBodyBiped
			Default Value: 
		Parameter 1:
			Name: effector
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
		Parameter 2:
			Name: type
			Type: RootMotion.FinalIK.InteractionObject/WeightCurve/Type
			Default Value: 
		Parameter 3:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: GetTarget:
		Accessibility: Private
		Return Type: UnityEngine.Transform
		File Offset 0x04FE3F70
		Ram Offset 0x184fe5170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: GetWeightCurveIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04FE44B0
		Ram Offset 0x184fe56b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weightCurveType
			Type: RootMotion.FinalIK.InteractionObject/WeightCurve/Type
			Default Value: 
	Method: GetMultiplierIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04FE3D70
		Ram Offset 0x184fe4f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weightCurveType
			Type: RootMotion.FinalIK.InteractionObject/WeightCurve/Type
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE49B0
		Ram Offset 0x184fe5bb0
		Virtual Method Slot: 65535
