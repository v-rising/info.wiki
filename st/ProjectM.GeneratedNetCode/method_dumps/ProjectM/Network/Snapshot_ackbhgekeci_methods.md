Type: Snapshot_ackbhgekeci


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ackbhgekeci
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 8 = 8
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 2) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 2 = 2

		    [instruction error - managed method being called is null]
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18377BBFF
            endif

		    netBuffer.Write()
		    System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		    netBuffer.Write(single) //(Single source)

		    INSN_18377BBFF:

		    if (item == 0)
                goto INSN_18377BC22
            endif
		    ulong local28 = 0
		    System.Int32 3 = 3

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_18377BC22:

		    if (item == 0)
                goto INSN_18377BC65
            endif

		    ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		    INSN_18377BC65:
		    System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		    netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18377BCCE
        endif
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18377BCCE
        endif

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_18377BCCE:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ackbhgekeci
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 2) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Single single = netBuffer.ReadFloat()
		        this.StaticTransformCompatible_NonStaticTransform_Height = single
		    endif
            

		    if (boolean2 == False)
                goto INSN_18377B956
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		    INSN_18377B956:

		    if (boolean3 == False)
                goto INSN_18377B974
            endif
		    ulong local24 = 0
		    System.Int32 3 = 3

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local24, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int32

		    INSN_18377B974:

		    if (boolean4 == False)
                goto INSN_18377B9BC
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant32

		    INSN_18377B9BC:

		    System.Boolean boolean5 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean5
		endif
        

		if (local3 == 0)
            goto INSN_18377BA04
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_18377BA04
        endif
		ulong local33 = 0

		System.Int32 int322 = netBuffer.ReadRangedInteger(local33, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int322

		INSN_18377BA04:
		return


