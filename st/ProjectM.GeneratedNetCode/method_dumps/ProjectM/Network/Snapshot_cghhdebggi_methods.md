Type: Snapshot_cghhdebggi


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cghhdebggi
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 14 = 14
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)
		        System.Int32 6 = 6

		        System.Int32 int32 = netBuffer.WriteRangedInteger()
		    endif
            

		    if (item == 0)
                goto INSN_182A29E86
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_182A29DEF
            endif
		    System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		    netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		    INSN_182A29DEF:

		    if (item == 0)
                goto INSN_182A29E14
            endif

		    netBuffer.Write()
		    System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		    netBuffer.Write(single) //(Single source)

		    INSN_182A29E14:

		    if (item == 0)
                goto INSN_182A29E35
            endif
		    System.Int32 3 = 3

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_182A29E35:

		    if (item == 0)
                goto INSN_182A29E6D
            endif

		    ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		    INSN_182A29E6D:
		    System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		    netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		    INSN_182A29E86:

		    if ( == 0)
                goto INSN_182A29EF8
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int322) //(Boolean value)

		    if (int322 == 0)
                goto INSN_182A29EF8
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_182A29EF8:

		    if (item == 0)
                goto INSN_182A29F40
            endif
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_182A29F40
            endif

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_182A29F40:

		    if (item == 0)
                goto INSN_182A2A147
            endif
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int323) //(Boolean value)

		    if (int323 == 0)
                goto INSN_182A2A147
            endif
		    System.Int32 unitLevel_Level = this.UnitLevel_Level

		    if (unitLevel_Level <= 200)
                goto INSN_182A2A124
            endif
		    System.Object[] local57 = new System.Object[4]

		    if (local57 == 0)
                goto INSN_182A29FDC
            endif

		    if (local57 == 0)
                goto INSN_182A2A16B
            endif

		    INSN_182A29FDC:
		    local57[0] = local57
		    System.Int32 unitLevel_Level2 = this.UnitLevel_Level

		    if (unitLevel_Level2 == 0)
                goto INSN_182A2A02B
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_182A2A18B
            endif

		    INSN_182A2A02B:
		    local57[1] = unitLevel_Level2

		    if (unitLevel_Level2 == 0)
                goto INSN_182A2A07B
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_182A2A1AB
            endif

		    INSN_182A2A07B:
		    local57[2] = unitLevel_Level2

		    if (unitLevel_Level2 == 0)
                goto INSN_182A2A0C8
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_182A2A1CB
            endif

		    INSN_182A2A0C8:
		    local57[3] = unitLevel_Level2

		    System.String string = System.String.Format("Synced Integer '(int)UnitLevel_Level' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local57) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Int32 unitLevel_Level3 = this.UnitLevel_Level

		    INSN_182A2A124:
		    ulong local66 = 0

		    System.Int32 int324 = netBuffer.WriteRangedInteger(local66, 200, 200) //(Int32 min, Int32 max, Int32 value)

		    INSN_182A2A147:
		    return
		    throw new System.NullReferenceException()

		    INSN_182A2A16B:

		    INSN_182A2A18B:

		    INSN_182A2A1AB:

		    INSN_182A2A1CB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cghhdebggi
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

		    if (boolean != False)
		        ulong local15 = 0
		        System.Int32 6 = 6

		        System.Int32 int32 = netBuffer.ReadRangedInteger(local15, 6) //(Int32 min, Int32 max)
		        this.PlacementDestroyData_DestroyReason = int32
		    endif
            

		    if (local3 == 0)
                goto INSN_182A29A84
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_182A299E8
            endif

		    System.Single single = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single

		    INSN_182A299E8:

		    if (boolean3 == False)
                goto INSN_182A29A0D
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		    INSN_182A29A0D:

		    if (boolean4 == False)
                goto INSN_182A29A27
            endif
		    ulong local32 = 0
		    System.Int32 3 = 3

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local32, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int322

		    INSN_182A29A27:

		    if (boolean5 == False)
                goto INSN_182A29A68
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant39

		    INSN_182A29A68:

		    System.Boolean boolean6 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean6

		    INSN_182A29A84:

		    if (local3 == 0)
                goto INSN_182A29AF2
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_182A29AF2
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182A29AF2:

		    if (local3 == 0)
                goto INSN_182A29B1C
            endif

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    if (boolean8 == False)
                goto INSN_182A29B1C
            endif
		    ulong local48 = 0

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local48, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int323

		    INSN_182A29B1C:

		    if (local3 == 0)
                goto INSN_182A29B46
            endif

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    if (boolean9 == False)
                goto INSN_182A29B46
            endif
		    ulong local53 = 0

		    System.Int32 int324 = netBuffer.ReadRangedInteger(local53, 200) //(Int32 min, Int32 max)
		    this.UnitLevel_Level = int324

		    INSN_182A29B46:
		    return


