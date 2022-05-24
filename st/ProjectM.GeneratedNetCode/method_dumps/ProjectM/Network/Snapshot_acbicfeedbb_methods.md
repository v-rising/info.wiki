Type: Snapshot_acbicfeedbb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acbicfeedbb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 3) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		    else
		    endif
            

		    if (item == 0)
                goto INSN_181BB1071
            endif
		    ProjectM.Network.NetworkId castleRoofOrnaments_NorthOrnament = this.CastleRoofOrnaments_NorthOrnament

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleRoofOrnaments_NorthOrnament) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_181BB1071:

		    if (item == 0)
                goto INSN_181BB10BC
            endif
		    ProjectM.Network.NetworkId castleRoofOrnaments_SouthOrnament = this.CastleRoofOrnaments_SouthOrnament

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleRoofOrnaments_SouthOrnament) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_181BB10BC:

		    if (item == 0)
                goto INSN_181BB1107
            endif
		    ProjectM.Network.NetworkId castleRoofOrnaments_WestOrnament = this.CastleRoofOrnaments_WestOrnament

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleRoofOrnaments_WestOrnament) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean4 = .TryAdd()

		    INSN_181BB1107:
		endif
        

		if ( == 0)
            goto INSN_181BB1249
        endif
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (item == 0)
            goto INSN_181BB11BC
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_181BB11BC:

		if (item == 0)
            goto INSN_181BB11E1
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_181BB11E1:

		if (item == 0)
            goto INSN_181BB1202
        endif
		System.Int32 3 = 3

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_181BB1202:

		if (item == 0)
            goto INSN_181BB123A
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_181BB123A:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		INSN_181BB1249:

		if (item == 0)
            goto INSN_181BB12B4
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_181BB12B4
        endif

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_181BB12B4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acbicfeedbb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 3 = 3
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 3) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.CastleRoofOrnaments_EastOrnament = networkId

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()
		    else
		    endif
            

		    if (boolean2 == False)
                goto INSN_181BB0BED
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleRoofOrnaments_NorthOrnament = networkId2

		    [instruction error - managed method being called is null]
		    ulong local27 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_181BB0BED:
		    ulong local28 = 0

		    if (boolean3 == False)
                goto INSN_181BB0C4B
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleRoofOrnaments_SouthOrnament = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_181BB0C4B:

		    if ( == 0)
                goto INSN_181BB0CA8
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleRoofOrnaments_WestOrnament = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_181BB0CA8:
		endif
        

		if ( == 0)
            goto INSN_181BB0D93
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_181BB0D05
        endif

		System.Single single = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single

		INSN_181BB0D05:

		if (boolean6 == False)
            goto INSN_181BB0D2A
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		INSN_181BB0D2A:

		if (boolean7 == False)
            goto INSN_181BB0D44
        endif
		ulong local52 = 0
		System.Int32 3 = 3

		System.Int32 int32 = netBuffer.ReadRangedInteger(local52, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int32

		INSN_181BB0D44:

		if (boolean8 == False)
            goto INSN_181BB0D85
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant63

		INSN_181BB0D85:

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean9

		INSN_181BB0D93:

		if (local3 == 0)
            goto INSN_181BB0DE4
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_181BB0DE4
        endif
		ulong local61 = 0

		System.Int32 int322 = netBuffer.ReadRangedInteger(local61, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int322

		INSN_181BB0DE4:
		return


