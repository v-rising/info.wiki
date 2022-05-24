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
		File Offset 0x04B80EC0
		Ram Offset 0x184b81ac0
		Virtual Method Slot: 65535

	Method: InitIndicatorCache:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80F70
		Ram Offset 0x184b81b70
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B81020
		Ram Offset 0x184b81c20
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
		File Offset 0x04B81400
		Ram Offset 0x184b82000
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
		File Offset 0x04B813E0
		Ram Offset 0x184b81fe0
		Virtual Method Slot: 65535

	Method: RightButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B813F0
		Ram Offset 0x184b81ff0
		Virtual Method Slot: 65535

	Method: TryChangeIndex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B816D0
		Ram Offset 0x184b822d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: indexAdd
			Type: System.Int32
			Default Value: 
	Method: SetValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B81470
		Ram Offset 0x184b82070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CheckButtons:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80ED0
		Ram Offset 0x184b81ad0
		Virtual Method Slot: 65535

	Method: UpdateSelectedIndexIndicator:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B81760
		Ram Offset 0x184b82360
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
