Type: StunShared.UI.EntryGroupBase`2:
	Base Class: 
		System.Object

	Interfaces:

	Field: OnEntryInitialized
		Type: System.Action`2<T,E>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OnEntryUpdate
		Type: System.Action`2<T,E>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _EntryCache
		Type: StunShared.UI.UI_Cache`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _CachedLayoutGroup
		Type: UnityEngine.UI.LayoutGroup
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _CachedVerticalContentSizeFitter
		Type: UnityEngine.UI.ContentSizeFitter
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _CachedHorizontalContentSizeFitter
		Type: UnityEngine.UI.ContentSizeFitter
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _PreviousLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_EntryCache:
		Accessibility: Public
		Return Type: StunShared.UI.UI_Cache`1<T>
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: get_Parent:
		Accessibility: Public
		Return Type: UnityEngine.RectTransform
		File Offset 0x011DF9A0
		Ram Offset 0x1811e0ba0
		Virtual Method Slot: 65535

	Method: GetEntry:
		Accessibility: Public
		Return Type: T
		File Offset 0x02BFC5C0
		Ram Offset 0x182bfd7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: get_StartIndex:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 4

	Method: get_EndIndex:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x00E15240
		Ram Offset 0x180e16440
		Virtual Method Slot: 5

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C05530
		Ram Offset 0x182c06730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefab
			Type: T
			Default Value: 
		Parameter 1:
			Name: parent
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 2:
			Name: cachedEntries
			Type: System.Int32
			Default Value: -1
		Parameter 3:
			Name: preInstantiatedEntries
			Type: System.Collections.Generic.List`1<T>
			Default Value: 
	Method: RefreshEntries:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C04800
		Ram Offset 0x182c05a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entryData
			Type: Unity.Collections.NativeArray`1<E>
			Default Value: 
	Method: RefreshEntries:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C001E0
		Ram Offset 0x182c013e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entryData
			Type: System.Collections.Generic.List`1<E>
			Default Value: 
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BFC590
		Ram Offset 0x182bfd790
		Virtual Method Slot: 65535
