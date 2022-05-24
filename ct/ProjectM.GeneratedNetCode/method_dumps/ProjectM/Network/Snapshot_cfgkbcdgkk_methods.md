Type: Snapshot_cfgkbcdgkk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfgkbcdgkk
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 12 = 12
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18433684B
            endif

		    netBuffer.Write()
		    System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		    netBuffer.Write(single) //(Single source)

		    INSN_18433684B:

		    if (item == 0)
                goto INSN_18433686C
            endif
		    System.Int32 3 = 3

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_18433686C:

		    if (item == 0)
                goto INSN_1843368A7
            endif

		    ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		    INSN_1843368A7:
		    System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		    netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		endif
        

		if ( == 0)
            goto INSN_184336935
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184336935
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_184336935:

		if (item == 0)
            goto INSN_184336979
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184336979
        endif

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_184336979:

		if (item == 0)
            goto INSN_184336B79
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(int322) //(Boolean value)

		if (int322 == 0)
            goto INSN_184336B79
        endif
		System.Int32 unitLevel_Level = this.UnitLevel_Level

		if (unitLevel_Level <= 200)
            goto INSN_184336B5A
        endif
		System.Object[] local50 = new System.Object[4]

		if (local50 == 0)
            goto INSN_184336A15
        endif

		if (local50 == 0)
            goto INSN_184336B9D
        endif

		INSN_184336A15:
		local50[0] = local50
		System.Int32 unitLevel_Level2 = this.UnitLevel_Level

		if (unitLevel_Level2 == 0)
            goto INSN_184336A64
        endif

		if (unitLevel_Level2 == 0)
            goto INSN_184336BBD
        endif

		INSN_184336A64:
		local50[1] = unitLevel_Level2

		if (unitLevel_Level2 == 0)
            goto INSN_184336AB1
        endif

		if (unitLevel_Level2 == 0)
            goto INSN_184336BDD
        endif

		INSN_184336AB1:
		local50[2] = unitLevel_Level2

		if (unitLevel_Level2 == 0)
            goto INSN_184336AFE
        endif

		if (unitLevel_Level2 == 0)
            goto INSN_184336BFD
        endif

		INSN_184336AFE:
		local50[3] = unitLevel_Level2

		System.String string = System.String.Format("Synced Integer '(int)UnitLevel_Level' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local50) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Int32 unitLevel_Level3 = this.UnitLevel_Level

		INSN_184336B5A:
		ulong local57 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local57, 200, 200) //(Int32 min, Int32 max, Int32 value)

		INSN_184336B79:
		return
		throw new System.NullReferenceException()

		INSN_184336B9D:

		INSN_184336BBD:

		INSN_184336BDD:

		INSN_184336BFD:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfgkbcdgkk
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

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Single single = netBuffer.ReadFloat()
		        this.StaticTransformCompatible_NonStaticTransform_Height = single
		    endif
            

		    if (boolean2 == False)
                goto INSN_18433649A
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		    INSN_18433649A:

		    if (boolean3 == False)
                goto INSN_1843364B3
            endif
		    ulong local26 = 0
		    System.Int32 3 = 3

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local26, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int32

		    INSN_1843364B3:

		    if (boolean4 == False)
                goto INSN_1843364F3
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant34

		    INSN_1843364F3:

		    System.Boolean boolean5 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean5
		endif
        

		if (local3 == 0)
            goto INSN_184336582
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184336582
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184336582:

		if (local3 == 0)
            goto INSN_1843365C5
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_1843365C5
        endif
		ulong local42 = 0

		System.Int32 int322 = netBuffer.ReadRangedInteger(local42, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int322

		INSN_1843365C5:

		if (local3 == 0)
            goto INSN_1843365F6
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_1843365F6
        endif
		ulong local47 = 0

		System.Int32 int323 = netBuffer.ReadRangedInteger(local47, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int323

		INSN_1843365F6:
		return


