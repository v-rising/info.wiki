Type: ProjectM.UI.PlacementFeedbackElement:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: CanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LoadSpinner
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MessageText
		Type: LocalizedText
		Offset in Defining Type: 0x28
		Has Default: False

	Field: StatusText
		Type: LocalizedText
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CalcText
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _MemoizedColor
		Type: StunShared.UI.MemoizedColor
		Offset in Defining Type: 0x40
		Has Default: False

	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00830FF0
		Ram Offset 0x180831bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: isPlacing
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: allRequirementsMet
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: analyzeData
			Type: ProjectM.UI.AnalyzeBloodFountainPlacement
			Default Value: 
		Parameter 4:
			Name: placementFeedbackSettingsAccessor
			Type: SingletonAccessor`1<ProjectM.HUD.BloodFountainPlacementFeedbackSettingsSingleton>
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x008315E0
		Ram Offset 0x1808321e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
