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
		File Offset 0x0386EC20
		Ram Offset 0x18386f820
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386EAE0
		Ram Offset 0x18386f6e0
		Virtual Method Slot: 65535

	Method: OpenTutorial1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386EB20
		Ram Offset 0x18386f720
		Virtual Method Slot: 65535

	Method: OpenTutorial2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386EB60
		Ram Offset 0x18386f760
		Virtual Method Slot: 65535

	Method: OpenTutorial3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386EBA0
		Ram Offset 0x18386f7a0
		Virtual Method Slot: 65535

	Method: OpenTutorial4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386EBE0
		Ram Offset 0x18386f7e0
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386EC70
		Ram Offset 0x18386f870
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386D360
		Ram Offset 0x18386df60
		Virtual Method Slot: 65535

	Method: get_length:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DCE10
		Ram Offset 0x1811dda10
		Virtual Method Slot: 65535

	Method: set_length:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386EE10
		Ram Offset 0x18386fa10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_lastUsedInteractionSystem:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionSystem
		File Offset 0x0010D690
		Ram Offset 0x18010e290
		Virtual Method Slot: 65535

	Method: set_lastUsedInteractionSystem:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0087E920
		Ram Offset 0x18087f520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: RootMotion.FinalIK.InteractionSystem
			Default Value: 
	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386E820
		Ram Offset 0x18386f420
		Virtual Method Slot: 65535

	Method: get_lookAtTarget:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x0386ED10
		Ram Offset 0x18386f910
		Virtual Method Slot: 65535

	Method: GetTarget:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionTarget
		File Offset 0x0386E0E0
		Ram Offset 0x18386ece0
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
		File Offset 0x0386DFB0
		Ram Offset 0x18386ebb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: RootMotion.FinalIK.InteractionObject/WeightCurve/Type
			Default Value: 
	Method: GetTargets:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.InteractionTarget[]
		File Offset 0x0087E890
		Ram Offset 0x18087f490
		Virtual Method Slot: 65535

	Method: GetTarget:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x0386E300
		Ram Offset 0x18386ef00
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
		File Offset 0x0087E920
		Ram Offset 0x18087f520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: interactionSystem
			Type: RootMotion.FinalIK.InteractionSystem
			Default Value: 
	Method: Apply:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386D3A0
		Ram Offset 0x18386dfa0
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
		File Offset 0x0386E4D0
		Ram Offset 0x18386f0d0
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
		File Offset 0x0386ED90
		Ram Offset 0x18386f990
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386EC60
		Ram Offset 0x18386f860
		Virtual Method Slot: 65535

	Method: Apply:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386D960
		Ram Offset 0x18386e560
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
		File Offset 0x0386E270
		Ram Offset 0x18386ee70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effectorType
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: GetWeightCurveIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0386E7B0
		Ram Offset 0x18386f3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weightCurveType
			Type: RootMotion.FinalIK.InteractionObject/WeightCurve/Type
			Default Value: 
	Method: GetMultiplierIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0386E070
		Ram Offset 0x18386ec70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weightCurveType
			Type: RootMotion.FinalIK.InteractionObject/WeightCurve/Type
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386ECB0
		Ram Offset 0x18386f8b0
		Virtual Method Slot: 65535
