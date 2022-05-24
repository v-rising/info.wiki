Type: ProjectM.UI.ActionWheel:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:
		StunShared.UI.IInitializeableUI

	Field: CachPartCount
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PartDistanceFromCenter
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: WheelSpaceBetweenParts
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: DisabledPartColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x34
		Has Default: False

	Field: LockedPartColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x44
		Has Default: False

	Field: UnlockedPartColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x54
		Has Default: False

	Field: SelectPartColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x64
		Has Default: False

	Field: Parent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Center
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Exit
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ActionWheelPartPrefab
		Type: ProjectM.UI.ActionWheelPart
		Offset in Defining Type: 0x98
		Has Default: False

	Field: ActionWheelPartImagePrefab
		Type: ProjectM.UI.ActionWheelPartImage
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: PartParent
		Type: UnityEngine.Transform
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: Shapeshift_NormalForm
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: BatLanding
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: LKey_Undiscovered
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <SelectedPart>k__BackingField
		Type: ProjectM.UI.ActionWheelPart
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _ActionWheelPartList
		Type: System.Collections.Generic.List`1<ProjectM.UI.ActionWheelPart>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _ActionWheelPartIconList
		Type: System.Collections.Generic.List`1<ProjectM.UI.ActionWheelPartImage>
		Offset in Defining Type: 0xE0
		Has Default: False

	Method: get_SelectedPart:
		Accessibility: Public
		Return Type: ProjectM.UI.ActionWheelPart
		File Offset 0x00C87940
		Ram Offset 0x180c88b40
		Virtual Method Slot: 65535

	Method: set_SelectedPart:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C87740
		Ram Offset 0x180c88940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.ActionWheelPart
			Default Value: 
	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02558C90
		Ram Offset 0x182559e90
		Virtual Method Slot: 4

	Method: GenerateWheel:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02558420
		Ram Offset 0x182559620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: actionList
			Type: System.Collections.Generic.List`1<ProjectM.UI.ActionWheelData>
			Default Value: 
	Method: FindDegree:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x025583D0
		Ram Offset 0x1825595d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vector
			Type: UnityEngine.Vector2
			Default Value: 
	Method: UpdateWheel:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02558D60
		Ram Offset 0x182559f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isGamepad
			Type: System.Boolean
			Default Value: 
	Method: IsVisible:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x02558C70
		Ram Offset 0x182559e70
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02559750
		Ram Offset 0x18255a950
		Virtual Method Slot: 65535
