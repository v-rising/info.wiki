Type: Snapshot_fdkkidgb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fdkkidgb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 16 = 16
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 6) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)
		        ulong local19 = 0

		        if (local19 <= constant32)
		        endif
                
		        System.Object[] local20 = new System.Object[4]

		        if (local20 == 0)
                    goto INSN_184DB75BB
                endif

		        if (local20 == 0)
                    goto INSN_184DB7BED
                endif

		        INSN_184DB75BB:
		        local20[0] = local20

		        if (local20 == 0)
                    goto INSN_184DB760D
                endif

		        if (local20 == 0)
                    goto INSN_184DB7C0D
                endif

		        INSN_184DB760D:
		        local20[1] = local20

		        if (local20 == 0)
                    goto INSN_184DB765D
                endif

		        if (local20 == 0)
                    goto INSN_184DB7C2D
                endif

		        INSN_184DB765D:
		        local20[2] = local20

		        if (local20 == 0)
                    goto INSN_184DB76AD
                endif

		        if (local20 == 0)
                    goto INSN_184DB7C4D
                endif

		        INSN_184DB76AD:
		        local20[3] = local20

		        System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local20) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184DB771A
                endif

		        INSN_184DB771A:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184DB7731
                endif

		        if (local19 <= 10000)
                    goto INSN_184DB7734
                endif

		        INSN_184DB7731:
		        ulong local27 = 0

		        INSN_184DB7734:
		        ulong local29 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local27, local29, 10000, local30) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_184DB77B9
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184DB77B9
            endif
		    System.Int32 6 = 6

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_184DB77B9:

		    if (item == 0)
                goto INSN_184DB78ED
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    netBuffer.Write(int32) //(Boolean value)

		    netBuffer.Write(int32) //(Boolean value)

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_184DB7860
            endif
		    System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		    netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		    INSN_184DB7860:

		    if (int32 == 0)
                goto INSN_184DB7885
            endif

		    netBuffer.Write()
		    System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		    netBuffer.Write(single) //(Single source)

		    INSN_184DB7885:

		    if (int32 == 0)
                goto INSN_184DB78A6
            endif
		    System.Int32 3 = 3

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_184DB78A6:

		    if (int32 == 0)
                goto INSN_184DB78DE
            endif

		    ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		    INSN_184DB78DE:
		    System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		    netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		    INSN_184DB78ED:
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int322) //(Boolean value)

		    if (int322 == 0)
                goto INSN_184DB795F
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184DB795F:
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_184DB79A8
            endif

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184DB79A8:
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int323) //(Boolean value)

		    if (int323 == 0)
                goto INSN_184DB7BB0
            endif
		    System.Int32 unitLevel_Level = this.UnitLevel_Level

		    if (unitLevel_Level <= 200)
                goto INSN_184DB7B8D
            endif
		    System.Object[] local73 = new System.Object[4]

		    if (local73 == 0)
                goto INSN_184DB7A45
            endif

		    if (local73 == 0)
                goto INSN_184DB7C6D
            endif

		    INSN_184DB7A45:
		    local73[0] = local73
		    System.Int32 unitLevel_Level2 = this.UnitLevel_Level

		    if (unitLevel_Level2 == 0)
                goto INSN_184DB7A94
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_184DB7C93
            endif

		    INSN_184DB7A94:
		    local73[1] = unitLevel_Level2

		    if (unitLevel_Level2 == 0)
                goto INSN_184DB7AE4
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_184DB7CB3
            endif

		    INSN_184DB7AE4:
		    local73[2] = unitLevel_Level2

		    if (unitLevel_Level2 == 0)
                goto INSN_184DB7B31
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_184DB7CD3
            endif

		    INSN_184DB7B31:
		    local73[3] = unitLevel_Level2

		    System.String string2 = System.String.Format("Synced Integer '(int)UnitLevel_Level' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local73) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Int32 unitLevel_Level3 = this.UnitLevel_Level

		    INSN_184DB7B8D:
		    ulong local82 = 0

		    System.Int32 int324 = netBuffer.WriteRangedInteger(local82, 200, 200) //(Int32 min, Int32 max, Int32 value)

		    INSN_184DB7BB0:
		    return
		    throw new System.NullReferenceException()

		    INSN_184DB7BED:

		    INSN_184DB7C0D:

		    INSN_184DB7C2D:

		    INSN_184DB7C4D:

		    INSN_184DB7C6D:

		    INSN_184DB7C93:

		    INSN_184DB7CB3:

		    INSN_184DB7CD3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fdkkidgb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 6 = 6
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 6) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local15 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local15, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.LifeTime_Duration = single
		    endif
            

		    if (local3 == 0)
                goto INSN_184DB7170
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184DB7170
            endif
		    ulong local21 = 0
		    System.Int32 6 = 6

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local21, 6) //(Int32 min, Int32 max)
		    this.PlacementDestroyData_DestroyReason = int32

		    INSN_184DB7170:

		    if (local3 == 0)
                goto INSN_184DB7254
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_184DB71C2
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single2

		    INSN_184DB71C2:

		    if (boolean4 == False)
                goto INSN_184DB71E5
            endif

		    System.Single single3 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single4

		    INSN_184DB71E5:

		    if (boolean5 == False)
                goto INSN_184DB71FE
            endif
		    ulong local38 = 0
		    System.Int32 3 = 3

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local38, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int322

		    INSN_184DB71FE:

		    if (boolean6 == False)
                goto INSN_184DB723E
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant50

		    INSN_184DB723E:

		    System.Boolean boolean7 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean7

		    INSN_184DB7254:

		    if (local3 == 0)
                goto INSN_184DB72C2
            endif

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    if (boolean8 == False)
                goto INSN_184DB72C2
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184DB72C2:

		    if (local3 == 0)
                goto INSN_184DB72EB
            endif

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    if (boolean9 == False)
                goto INSN_184DB72EB
            endif
		    ulong local54 = 0

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local54, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int323

		    INSN_184DB72EB:

		    if ( == 0)
                goto INSN_184DB7316
            endif

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    if (boolean10 == False)
                goto INSN_184DB7316
            endif
		    ulong local59 = 0

		    System.Int32 int324 = netBuffer.ReadRangedInteger(local59, 200) //(Int32 min, Int32 max)
		    this.UnitLevel_Level = int324

		    INSN_184DB7316:
		    return


