Type: ProjectM.UI.CustomGameSettings_Selector:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.CustomGameSettings_Selector/<>c__DisplayClass17_0

	Field: Modified
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HeaderText
		Type: LocalizedText
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SelectorPrevButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SelectorNextButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SelectorText
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: IndexIndicatorNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x40
		Has Default: False

	Field: IndexIndicatorPrefab
		Type: ProjectM.UI.SelectorIndexIndicator
		Offset in Defining Type: 0x48
		Has Default: False

	Field: InfoButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ResetButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _OnValueChange
		Type: System.Action`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _LoopAround
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _UseIndexIndicator
		Type: System.Boolean
		Offset in Defining Type: 0x69
		Has Default: False

	Field: _CurrentIndex
		Type: System.Int32
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: _Keys
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _IndexIndicatorCache
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.SelectorIndexIndicator>
		Offset in Defining Type: 0x78
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE0700
		Ram Offset 0x182ae1900
		Virtual Method Slot: 65535

	Method: InitIndicatorCache:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE07B0
		Ram Offset 0x182ae19b0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE0860
		Ram Offset 0x182ae1a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: tooltipKey
			Type: System.Nullable`1<StunLocalization.LocalizationKey>
			Default Value: 
		Parameter 2:
			Name: defValue
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: initValue
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: keys
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
		Parameter 5:
			Name: loopAround
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: useIndexIndicator
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: onValueChange
			Type: System.Action`2<System.Int32, System.Int32>
			Default Value: 
	Method: SetModified:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE0C40
		Ram Offset 0x182ae1e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modified
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: initDiff
			Type: System.Boolean
			Default Value: 
	Method: LeftButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE0C20
		Ram Offset 0x182ae1e20
		Virtual Method Slot: 65535

	Method: RightButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE0C30
		Ram Offset 0x182ae1e30
		Virtual Method Slot: 65535

	Method: TryChangeIndex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE0F10
		Ram Offset 0x182ae2110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: indexAdd
			Type: System.Int32
			Default Value: 
	Method: SetValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE0CB0
		Ram Offset 0x182ae1eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CheckButtons:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE0710
		Ram Offset 0x182ae1910
		Virtual Method Slot: 65535

	Method: UpdateSelectedIndexIndicator:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE0FA0
		Ram Offset 0x182ae21a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
