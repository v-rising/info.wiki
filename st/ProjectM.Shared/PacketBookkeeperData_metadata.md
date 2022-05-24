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
		File Offset 0x01D35B30
		Ram Offset 0x181d36730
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
		File Offset 0x01D354C0
		Ram Offset 0x181d360c0
		Virtual Method Slot: 4

	Method: BeginFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00830E10
		Ram Offset 0x180831a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frame
			Type: System.Int32
			Default Value: 
	Method: GetIndexInPacketInfos:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01D35790
		Ram Offset 0x181d36390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packetId
			Type: ProjectM.Network.PacketId
			Default Value: 
	Method: GetPacketInfo:
		Accessibility: Public
		Return Type: ProjectM.Network.PacketInfo
		File Offset 0x01D357D0
		Ram Offset 0x181d363d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packetId
			Type: ProjectM.Network.PacketId
			Default Value: 
	Method: GetEntitiesInPacket:
		Accessibility: Public
		Return Type: Unity.Collections.NativeSlice`1<ProjectM.Network.NetworkId>
		File Offset 0x01D35680
		Ram Offset 0x181d36280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packetId
			Type: ProjectM.Network.PacketId
			Default Value: 
	Method: GetDestroyedInPacket:
		Accessibility: Public
		Return Type: Unity.Collections.NativeSlice`1<Unity.Entities.Entity>
		File Offset 0x01D35570
		Ram Offset 0x181d36170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packetId
			Type: ProjectM.Network.PacketId
			Default Value: 
	Method: TryGetPacketContentAndConfirm:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D358C0
		Ram Offset 0x181d364c0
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
		File Offset 0x01D35820
		Ram Offset 0x181d36420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packetId
			Type: ProjectM.Network.PacketId
			Default Value: 
	Method: GetEntityStartIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01D35540
		Ram Offset 0x181d36140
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
		File Offset 0x01D35540
		Ram Offset 0x181d36140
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
		File Offset 0x01D35450
		Ram Offset 0x181d36050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userIndex
			Type: System.Int32
			Default Value: 