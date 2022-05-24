Type: ProjectM.Network.WeakRefTracker:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.Network.WeakRefTracker/WeakRefId
		ProjectM.Network.WeakRefTracker/NewEntityEntry

	Field: References_WeakRef_ToNetworkId
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.WeakRefTracker/WeakRefId,ProjectM.Network.NetworkId>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: References_ToNetworkId_FromWeakRef
		Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.Network.NetworkId,ProjectM.Network.WeakRefTracker/WeakRefId>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: NewEntities
		Type: Unity.Collections.NativeQueue`1<ProjectM.Network.WeakRefTracker/NewEntityEntry>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: SetBufferLength:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FEB370
		Ram Offset 0x180febf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromNetworkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: fieldId
			Type: ProjectM.Network.WeakRefFieldId
			Default Value: 
		Parameter 2:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: AddOrUpdateComponentWeakRef:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FEAFF0
		Ram Offset 0x180febbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: to
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 2:
			Name: fieldId
			Type: ProjectM.Network.WeakRefFieldId
			Default Value: 
	Method: AddOrUpdateBufferWeakRef:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FEAFB0
		Ram Offset 0x180febbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: to
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 2:
			Name: fieldId
			Type: ProjectM.Network.WeakRefFieldId
			Default Value: 
		Parameter 3:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: AddOrUpdateWeakRef:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FEB030
		Ram Offset 0x180febc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weakRef
			Type: ProjectM.Network.WeakRefTracker/WeakRefId
			Default Value: 
		Parameter 1:
			Name: to
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: AddWeakRef:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FEB160
		Ram Offset 0x180febd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weakRef
			Type: ProjectM.Network.WeakRefTracker/WeakRefId
			Default Value: 
		Parameter 1:
			Name: to
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FEB2F0
		Ram Offset 0x180febef0
		Virtual Method Slot: 65535

	Method: CreatePersistent:
		Accessibility: Public
		Return Type: ProjectM.Network.WeakRefTracker
		File Offset 0x00FEB1F0
		Ram Offset 0x180febdf0
		Virtual Method Slot: 65535
