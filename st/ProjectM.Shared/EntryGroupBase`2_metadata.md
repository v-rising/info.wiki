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
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: get_Parent:
		Accessibility: Public
		Return Type: UnityEngine.RectTransform
		File Offset 0x010C2B90
		Ram Offset 0x1810c3790
		Virtual Method Slot: 65535

	Method: GetEntry:
		Accessibility: Public
		Return Type: T
		File Offset 0x010B8270
		Ram Offset 0x1810b8e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: get_StartIndex:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 4

	Method: get_EndIndex:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x0061CBA0
		Ram Offset 0x18061d7a0
		Virtual Method Slot: 5

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010C08E0
		Ram Offset 0x1810c14e0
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
		File Offset 0x010BFFE0
		Ram Offset 0x1810c0be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entryData
			Type: Unity.Collections.NativeArray`1<E>
			Default Value: 
	Method: RefreshEntries:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010BB9C0
		Ram Offset 0x1810bc5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entryData
			Type: System.Collections.Generic.List`1<E>
			Default Value: 
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010B8240
		Ram Offset 0x1810b8e40
		Virtual Method Slot: 65535
