Type: Snapshot_cgbbhfbgbj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cgbbhfbgbj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 14 = 14
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (item != 0)

		    netBuffer.Write()
		endif
        

		if (item == 0)
            goto INSN_182A23CE7
        endif
		System.Int32 6 = 6

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_182A23CE7
        endif
		System.Int32 6 = 6

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_182A23CE7:

		if (item == 0)
            goto INSN_182A23E27
        endif
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		netBuffer.Write(int32) //(Boolean value)

		netBuffer.Write(int32) //(Boolean value)

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_182A23D91
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_182A23D91:

		if (int32 == 0)
            goto INSN_182A23DB6
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_182A23DB6:

		if (int32 == 0)
            goto INSN_182A23DD7
        endif
		System.Int32 3 = 3

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_182A23DD7:

		if (int32 == 0)
            goto INSN_182A23E0F
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_182A23E0F:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		INSN_182A23E27:

		if (item == 0)
            goto INSN_182A23E99
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(int322) //(Boolean value)

		if (int322 == 0)
            goto INSN_182A23E99
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_182A23E99:

		if (item == 0)
            goto INSN_182A23EE2
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_182A23EE2
        endif

		System.Int32 int323 = netBuffer.WriteRangedInteger()

		INSN_182A23EE2:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cgbbhfbgbj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean
		endif
        

		if (local3 == 0)
            goto INSN_182A23975
        endif

		System.Boolean boolean2 = netBuffer.ReadBoolean()

		if (boolean2 == False)
            goto INSN_182A23975
        endif
		ulong local17 = 0
		System.Int32 6 = 6

		System.Int32 int32 = netBuffer.ReadRangedInteger(local17, 6) //(Int32 min, Int32 max)
		this.PlacementDestroyData_DestroyReason = int32

		INSN_182A23975:

		if (local3 == 0)
            goto INSN_182A23A5E
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_182A239C7
        endif

		System.Single single = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single

		INSN_182A239C7:

		if (boolean4 == False)
            goto INSN_182A239EC
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		INSN_182A239EC:

		if (boolean5 == False)
            goto INSN_182A23A06
        endif
		ulong local34 = 0
		System.Int32 3 = 3

		System.Int32 int322 = netBuffer.ReadRangedInteger(local34, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int322

		INSN_182A23A06:

		if (boolean6 == False)
            goto INSN_182A23A47
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant40

		INSN_182A23A47:

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean7

		INSN_182A23A5E:

		if (local3 == 0)
            goto INSN_182A23ACC
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_182A23ACC
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182A23ACC:

		if (local3 == 0)
            goto INSN_182A23AF6
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_182A23AF6
        endif
		ulong local50 = 0

		System.Int32 int323 = netBuffer.ReadRangedInteger(local50, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int323

		INSN_182A23AF6:
		return


