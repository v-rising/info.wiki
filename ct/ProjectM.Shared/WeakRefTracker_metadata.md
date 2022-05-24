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
		File Offset 0x027E7AF0
		Ram Offset 0x1827e8cf0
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
		File Offset 0x027E7770
		Ram Offset 0x1827e8970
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
		File Offset 0x027E7730
		Ram Offset 0x1827e8930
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
		File Offset 0x027E77B0
		Ram Offset 0x1827e89b0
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
		File Offset 0x027E78E0
		Ram Offset 0x1827e8ae0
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
		File Offset 0x027E7A70
		Ram Offset 0x1827e8c70
		Virtual Method Slot: 65535

	Method: CreatePersistent:
		Accessibility: Public
		Return Type: ProjectM.Network.WeakRefTracker
		File Offset 0x027E7970
		Ram Offset 0x1827e8b70
		Virtual Method Slot: 65535
