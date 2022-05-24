Type: Snapshot_agkckkkggd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_agkckkkggd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local6 = 0
		System.Int32 17 = 17
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 7) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)
		System.Int32 6 = 6

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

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
            goto INSN_1835CE3C0
        endif
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_1835CE3C0
        endif

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()

		INSN_1835CE3C0:

		if (item == 0)
            goto INSN_1835CE401
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_1835CE401
        endif
		System.Int32 6 = 6

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_1835CE401:

		if (item == 0)
            goto INSN_1835CE53C
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		netBuffer.Write(int32) //(Boolean value)

		netBuffer.Write(int32) //(Boolean value)

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_1835CE4A8
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_1835CE4A8:

		if (int32 == 0)
            goto INSN_1835CE4CD
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_1835CE4CD:

		if (int32 == 0)
            goto INSN_1835CE4F0
        endif
		ulong local50 = 0
		System.Int32 3 = 3

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_1835CE4F0:

		if (int32 == 0)
            goto INSN_1835CE52B
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_1835CE52B:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		INSN_1835CE53C:
		ulong local57 = 0

		if ( == 0)
            goto INSN_1835CE5B1
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(int322) //(Boolean value)

		if (int322 == 0)
            goto INSN_1835CE5B1
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_1835CE5B1:

		if ( == 0)
            goto INSN_1835CE5F6
        endif
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_1835CE5F6
        endif

		System.Int32 int323 = netBuffer.WriteRangedInteger()

		INSN_1835CE5F6:

		if ( == 0)
            goto INSN_1835CE7F7
        endif
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(int323) //(Boolean value)

		if (int323 == 0)
            goto INSN_1835CE7F7
        endif
		System.Int32 unitLevel_Level = this.UnitLevel_Level

		if (unitLevel_Level <= 200)
            goto INSN_1835CE7D8
        endif
		System.Object[] local72 = new System.Object[4]

		if (local72 == 0)
            goto INSN_1835CE693
        endif

		if (local72 == 0)
            goto INSN_1835CE81E
        endif

		INSN_1835CE693:
		local72[0] = local72
		System.Int32 unitLevel_Level2 = this.UnitLevel_Level

		if (unitLevel_Level2 == 0)
            goto INSN_1835CE6E2
        endif

		if (unitLevel_Level2 == 0)
            goto INSN_1835CE83E
        endif

		INSN_1835CE6E2:
		local72[1] = unitLevel_Level2

		if (unitLevel_Level2 == 0)
            goto INSN_1835CE72F
        endif

		if (unitLevel_Level2 == 0)
            goto INSN_1835CE85E
        endif

		INSN_1835CE72F:
		local72[2] = unitLevel_Level2

		if (unitLevel_Level2 == 0)
            goto INSN_1835CE77C
        endif

		if (unitLevel_Level2 == 0)
            goto INSN_1835CE87E
        endif

		INSN_1835CE77C:
		local72[3] = unitLevel_Level2

		System.String string = System.String.Format("Synced Integer '(int)UnitLevel_Level' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local72) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Int32 unitLevel_Level3 = this.UnitLevel_Level

		INSN_1835CE7D8:
		ulong local79 = 0

		System.Int32 int324 = netBuffer.WriteRangedInteger(local79, 200, 200) //(Int32 min, Int32 max, Int32 value)

		INSN_1835CE7F7:
		return
		throw new System.NullReferenceException()

		INSN_1835CE81E:

		INSN_1835CE83E:

		INSN_1835CE85E:

		INSN_1835CE87E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_agkckkkggd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 7 = 7
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 7) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)
		System.Int32 6 = 6

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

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
            goto INSN_1835CDE99
        endif

		System.Boolean boolean = netBuffer.ReadBoolean()

		if (boolean == False)
            goto INSN_1835CDE99
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.NetworkedSpawnChainChild_SpawnChain = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835CDE99:

		if (local4 == 0)
            goto INSN_1835CDEC1
        endif

		System.Boolean boolean2 = netBuffer.ReadBoolean()

		if (boolean2 == False)
            goto INSN_1835CDEC1
        endif
		ulong local35 = 0
		System.Int32 6 = 6

		System.Int32 int323 = netBuffer.ReadRangedInteger(local35, 6) //(Int32 min, Int32 max)
		this.PlacementDestroyData_DestroyReason = int323

		INSN_1835CDEC1:

		if (local4 == 0)
            goto INSN_1835CDFA1
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_1835CDF13
        endif

		System.Single single = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single

		INSN_1835CDF13:

		if (boolean4 == False)
            goto INSN_1835CDF38
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		INSN_1835CDF38:

		if (boolean5 == False)
            goto INSN_1835CDF52
        endif
		ulong local52 = 0
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.ReadRangedInteger(local52, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int324

		INSN_1835CDF52:

		if (boolean6 == False)
            goto INSN_1835CDF93
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant68

		INSN_1835CDF93:

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean7

		INSN_1835CDFA1:

		if ( == 0)
            goto INSN_1835CE011
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_1835CE011
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId3

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835CE011:

		if ( == 0)
            goto INSN_1835CE03D
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_1835CE03D
        endif
		ulong local68 = 0

		System.Int32 int325 = netBuffer.ReadRangedInteger(local68, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int325

		INSN_1835CE03D:

		if ( == 0)
            goto INSN_1835CE069
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_1835CE069
        endif
		ulong local73 = 0

		System.Int32 int326 = netBuffer.ReadRangedInteger(local73, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int326

		INSN_1835CE069:
		return


