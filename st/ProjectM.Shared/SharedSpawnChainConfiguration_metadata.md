Type: ProjectM.SharedSpawnChainConfiguration:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		ProjectM.SharedSpawnChainConfiguration/AutoChainTransitionArray
		ProjectM.SharedSpawnChainConfiguration/AutoChainTransition

	Field: SpawnChain
		Type: ProjectM.SpawnChainAsset
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AutoTransitions
		Type: ProjectM.SharedSpawnChainConfiguration/AutoChainTransitionArray
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MainElementOverride
		Type: ProjectM.SpawnChainAssetElement
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TileSettingsOverride
		Type: ProjectM.SpawnChainAssetElement
		Offset in Defining Type: 0x30
		Has Default: False

	Field: EditorVisualsOverride
		Type: ProjectM.SpawnChainAssetElement
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LoopOnTransitionEnd
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: EnforceSamePlacementShapesOnChildren
		Type: System.Boolean
		Offset in Defining Type: 0x41
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD08A0
		Ram Offset 0x180bd14a0
		Virtual Method Slot: 65535
