Type: ProjectM.AnimationCollection:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		ProjectM.AnimationCollection/CollectionTypes
		ProjectM.AnimationCollection/LocomotionSetupType
		ProjectM.AnimationCollection/Animation
		ProjectM.AnimationCollection/AdditiveAnimation
		ProjectM.AnimationCollection/RandomAnimation
		ProjectM.AnimationCollection/SimpleAnimation
		ProjectM.AnimationCollection/AdvancedAnimation
		ProjectM.AnimationCollection/ControllerSettingsCollection
		ProjectM.AnimationCollection/LayersArray
		ProjectM.AnimationCollection/AnimationControllerArray
		ProjectM.AnimationCollection/AnimationArray
		ProjectM.AnimationCollection/AdditiveAnimationArray
		ProjectM.AnimationCollection/RandomizedAnimationArray
		ProjectM.AnimationCollection/EndStance

	Static Field: PARAMETER_PREFIX
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: float_speed_auto_

	Field: DirectionalHitReactions
		Type: UnityEngine.AnimationClip[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CollectionType
		Type: ProjectM.AnimationCollection/CollectionTypes
		Offset in Defining Type: 0x20
		Has Default: False

	Field: IdleAnimation
		Type: UnityEngine.AnimationClip
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ReadyAnimation
		Type: UnityEngine.AnimationClip
		Offset in Defining Type: 0x30
		Has Default: False

	Field: LocomotionSettings
		Type: System.Collections.Generic.List`1<ProjectM.AnimationCollection/ControllerSettingsCollection>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: AnimatorLayers
		Type: ProjectM.AnimationCollection/LayersArray
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Controllers
		Type: ProjectM.AnimationCollection/AnimationControllerArray
		Offset in Defining Type: 0x48
		Has Default: False

	Field: AnimationClips
		Type: ProjectM.AnimationCollection/AnimationArray
		Offset in Defining Type: 0x50
		Has Default: False

	Field: AdditiveAnimationClips
		Type: ProjectM.AnimationCollection/AdditiveAnimationArray
		Offset in Defining Type: 0x58
		Has Default: False

	Field: RandomizedAnimationClips
		Type: ProjectM.AnimationCollection/RandomizedAnimationArray
		Offset in Defining Type: 0x60
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022C8910
		Ram Offset 0x1822c9b10
		Virtual Method Slot: 65535
