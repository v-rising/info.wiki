Type: ProjectM.Network.PacketBookkeeperData:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Field: PacketInfos
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.PacketInfo>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EntitiesInPacket
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DestroyedInPacket
		Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Frame
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MaxUserCount
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03870B50
		Ram Offset 0x183871d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxUserCount
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x038704E0
		Ram Offset 0x1838716e0
		Virtual Method Slot: 4

	Method: BeginFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC8780
		Ram Offset 0x180cc9980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frame
			Type: System.Int32
			Default Value: 
	Method: GetIndexInPacketInfos:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x038707B0
		Ram Offset 0x1838719b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packetId
			Type: ProjectM.Network.PacketId
			Default Value: 
	Method: GetPacketInfo:
		Accessibility: Public
		Return Type: ProjectM.Network.PacketInfo
		File Offset 0x038707F0
		Ram Offset 0x1838719f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packetId
			Type: ProjectM.Network.PacketId
			Default Value: 
	Method: GetEntitiesInPacket:
		Accessibility: Public
		Return Type: Unity.Collections.NativeSlice`1<ProjectM.Network.NetworkId>
		File Offset 0x038706A0
		Ram Offset 0x1838718a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packetId
			Type: ProjectM.Network.PacketId
			Default Value: 
	Method: GetDestroyedInPacket:
		Accessibility: Public
		Return Type: Unity.Collections.NativeSlice`1<Unity.Entities.Entity>
		File Offset 0x03870590
		Ram Offset 0x183871790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packetId
			Type: ProjectM.Network.PacketId
			Default Value: 
	Method: TryGetPacketContentAndConfirm:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x038708E0
		Ram Offset 0x183871ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packetId
			Type: ProjectM.Network.PacketId
			Default Value: 
		Parameter 1:
			Name: entitiesInPacket
			Type: Unity.Collections.NativeSlice`1<ProjectM.Network.NetworkId>
			Default Value: 
		Parameter 2:
			Name: destroyedInPacket
			Type: Unity.Collections.NativeSlice`1<Unity.Entities.Entity>
			Default Value: 
	Method: IsPacketIdWithinSavedRange:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03870840
		Ram Offset 0x183871a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packetId
			Type: ProjectM.Network.PacketId
			Default Value: 
	Method: GetEntityStartIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03870560
		Ram Offset 0x183871760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frame
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: userIndex
			Type: System.Int32
			Default Value: 
	Method: GetDestroyStartIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03870560
		Ram Offset 0x183871760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frame
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: userIndex
			Type: System.Int32
			Default Value: 
	Method: ClearForUser:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03870470
		Ram Offset 0x183871670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userIndex
			Type: System.Int32
			Default Value: 