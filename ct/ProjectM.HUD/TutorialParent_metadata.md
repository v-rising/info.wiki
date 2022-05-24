Type: ProjectM.UI.TutorialParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: Motions
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CraftingTutorial_Requirement
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BuildingTutorial_Requirement
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x38
		Has Default: False

	Field: JournalTutorial_Requirement
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _TutorialObjectives
		Type: System.Collections.Generic.List`1<ProjectM.UI.TutorialObjective>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _QueuedTutorialQuests
		Type: System.Collections.Generic.List`1<ProjectM.UI.TutorialObjective>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _CurrentQuest
		Type: StunShared.UI.TutorialObjectiveType
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _ActiveQuestTime
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: _CompleteDelayTime
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _AutoCompleteTime
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: _MinimumActiveTime
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _ActivationDelayTime
		Type: System.Single
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: _NextQuestHaveNoActivation
		Type: System.Boolean
		Offset in Defining Type: 0x70
		Has Default: False

	Method: Initialized:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027C4880
		Ram Offset 0x1827c5a80
		Virtual Method Slot: 65535

	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027C44B0
		Ram Offset 0x1827c56b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ShouldAutoComplete:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027C4A90
		Ram Offset 0x1827c5c90
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027C4AA0
		Ram Offset 0x1827c5ca0
		Virtual Method Slot: 65535

	Method: ClearAllActiveQuests:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x027C4690
		Ram Offset 0x1827c5890
		Virtual Method Slot: 65535

	Method: AddTutorialQuest:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027C44E0
		Ram Offset 0x1827c56e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tutorialQuestType
			Type: StunShared.UI.TutorialObjectiveType
			Default Value: 
		Parameter 1:
			Name: instaActivate
			Type: System.Boolean
			Default Value: False
	Method: HasTutorialQuest:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x027C46E0
		Ram Offset 0x1827c58e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tutorialQuestType
			Type: StunShared.UI.TutorialObjectiveType
			Default Value: 
	Method: GetCurrentQuest:
		Accessibility: Assembly
		Return Type: StunShared.UI.TutorialObjectiveType
		File Offset 0x00C81F80
		Ram Offset 0x180c83180
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027C4FC0
		Ram Offset 0x1827c61c0
		Virtual Method Slot: 65535
