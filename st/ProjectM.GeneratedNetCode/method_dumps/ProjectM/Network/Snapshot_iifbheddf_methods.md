Type: Snapshot_iifbheddf


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_iifbheddf
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local6 = 0
		System.Int32 11 = 11
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		if (item != 0)

		    System.Int32 length = netBuffer.Length

		    netBuffer.Write(length) //(Int32 source)

		    System.Int32 length2 = netBuffer.Length

		    if (length2 > 0)

		        ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		        local6 += 1

		        System.Int32 length3 = .Length
		    endif
            
		endif
        

		if ( == 0)
            goto INSN_1820BF8D1
        endif
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_1820BF8D1
        endif

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()

		INSN_1820BF8D1:

		if (item == 0)
            goto INSN_1820BFA09
        endif
		System.Int32 5 = 5

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		netBuffer.Write(boolean2) //(Boolean value)

		netBuffer.Write(boolean2) //(Boolean value)

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_1820BF978
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_1820BF978:

		if (boolean2 == False)
            goto INSN_1820BF99F
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_1820BF99F:

		if (boolean2 == False)
            goto INSN_1820BF9C0
        endif
		System.Int32 3 = 3

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_1820BF9C0:

		if (boolean2 == False)
            goto INSN_1820BF9F9
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_1820BF9F9:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		INSN_1820BFA09:

		if ( == 0)
            goto INSN_1820BFA6F
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_1820BFA6F
        endif

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_1820BFA6F:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_iifbheddf
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 4) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Int32 int32 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		    if (int32 > 0)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		        [instruction error - managed method being called is null]

		        .AddOrUpdateBufferWeakRef()

		        System.Int32 int322 = buffer_CastleBuildingAttachedChildrenBuffer.Add()
		        local5 += 1
		    endif
            
		endif
        

		if ( == 0)
            goto INSN_1820BF4E9
        endif

		System.Boolean boolean = netBuffer.ReadBoolean()

		if (boolean == False)
            goto INSN_1820BF4E9
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.NetworkedSpawnChainChild_SpawnChain = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1820BF4E9:

		if (local4 == 0)
            goto INSN_1820BF5C9
        endif

		System.Boolean boolean2 = netBuffer.ReadBoolean()

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean2 == False)
            goto INSN_1820BF53B
        endif

		System.Single single = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single

		INSN_1820BF53B:

		if (boolean3 == False)
            goto INSN_1820BF560
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		INSN_1820BF560:

		if (boolean4 == False)
            goto INSN_1820BF57A
        endif
		ulong local44 = 0
		System.Int32 3 = 3

		System.Int32 int323 = netBuffer.ReadRangedInteger(local44, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int323

		INSN_1820BF57A:

		if (boolean5 == False)
            goto INSN_1820BF5BB
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant59

		INSN_1820BF5BB:

		System.Boolean boolean6 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean6

		INSN_1820BF5C9:

		if (local4 == 0)
            goto INSN_1820BF5F3
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_1820BF5F3
        endif
		ulong local53 = 0

		System.Int32 int324 = netBuffer.ReadRangedInteger(local53, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int324

		INSN_1820BF5F3:
		return


