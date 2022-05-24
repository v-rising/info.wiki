Type: Snapshot_cjfdcbgfgj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjfdcbgfgj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 12 = 12
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (item != 0)

		    netBuffer.Write()
		endif
        

		if (item == 0)
            goto INSN_182A32E1F
        endif
		System.Int32 5 = 5

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (item == 0)
            goto INSN_182A32D86
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_182A32D86:

		if (item == 0)
            goto INSN_182A32DAB
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_182A32DAB:

		if (item == 0)
            goto INSN_182A32DCC
        endif
		System.Int32 3 = 3

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_182A32DCC:

		if (item == 0)
            goto INSN_182A32E04
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_182A32E04:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		ulong local38 = 0

		INSN_182A32E1F:

		if (item == 0)
            goto INSN_182A32E91
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_182A32E91
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_182A32E91:

		if (item == 0)
            goto INSN_182A32ED6
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_182A32ED6
        endif

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_182A32ED6:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjfdcbgfgj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 4) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean
		endif
        

		if (local3 == 0)
            goto INSN_182A32AB5
        endif

		System.Boolean boolean2 = netBuffer.ReadBoolean()

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean2 == False)
            goto INSN_182A32A1C
        endif

		System.Single single = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single

		INSN_182A32A1C:

		if (boolean3 == False)
            goto INSN_182A32A41
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		INSN_182A32A41:

		if (boolean4 == False)
            goto INSN_182A32A5B
        endif
		ulong local28 = 0
		System.Int32 3 = 3

		System.Int32 int32 = netBuffer.ReadRangedInteger(local28, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int32

		INSN_182A32A5B:

		if (boolean5 == False)
            goto INSN_182A32A9C
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant35

		INSN_182A32A9C:

		System.Boolean boolean6 = netBuffer.ReadBoolean()
		ulong local34 = 0
		this.StaticTransformCompatible_UseStaticTransform = boolean6

		INSN_182A32AB5:

		if (local3 == 0)
            goto INSN_182A32B1F
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_182A32B1F
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182A32B1F:

		if (local3 == 0)
            goto INSN_182A32B49
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_182A32B49
        endif
		ulong local44 = 0

		System.Int32 int322 = netBuffer.ReadRangedInteger(local44, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int322

		INSN_182A32B49:
		return


