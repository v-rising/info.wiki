Type: ProjectM.UI.MainMenuCanvasBase:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:
		ProjectM.UI.IBaseCanvas
		Unity.Entities.ISingletonData

	Field: MenuViews
		Type: System.Collections.Generic.List`1<ProjectM.UI.ViewMapping>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MenuParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x30
		Has Default: False

	Field: EventSystemPrefab
		Type: UnityEngine.EventSystems.EventSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: VolumeGameObject
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x40
		Has Default: False

	Field: VersionParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _StudioManagerSystem
		Type: ProjectM.Audio.StudioManagerSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01067BF0
		Ram Offset 0x1810687f0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01067DB0
		Ram Offset 0x1810689b0
		Virtual Method Slot: 65535

	Method: TryInitStudioManager:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01067DB0
		Ram Offset 0x1810689b0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnApplicationFocus:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01067C70
		Ram Offset 0x181068870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inFocus
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
