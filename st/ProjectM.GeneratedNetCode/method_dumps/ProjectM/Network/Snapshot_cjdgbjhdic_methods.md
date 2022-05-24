Type: Snapshot_cjdgbjhdic


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjdgbjhdic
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
		          = this.

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_182A31910
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_182A31910
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local23 = 0

		    if (local23 > lifeTime_Duration)
                goto INSN_182A31701
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_182A318A3
            endif

		    INSN_182A31701:
		    System.Object[] local24 = new System.Object[4]

		    if (local24 == 0)
                goto INSN_182A31755
            endif

		    if (local24 == 0)
                goto INSN_182A31ACC
            endif

		    INSN_182A31755:
		    local24[0] = local24

		    if (local24 == 0)
                goto INSN_182A317A8
            endif

		    if (local24 == 0)
                goto INSN_182A31AEC
            endif

		    INSN_182A317A8:
		    local24[1] = local24

		    if (local24 == 0)
                goto INSN_182A317F8
            endif

		    if (local24 == 0)
                goto INSN_182A31B0C
            endif

		    INSN_182A317F8:
		    local24[2] = local24

		    if (local24 == 0)
                goto INSN_182A31848
            endif

		    if (local24 == 0)
                goto INSN_182A31B2C
            endif

		    INSN_182A31848:
		    local24[3] = local24

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local24) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_182A318A3:
		    local26 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_182A318B6
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_182A318B9
            endif

		    INSN_182A318B6:

		    INSN_182A318B9:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_182A318CD
            endif

		    if (local23 <= 10000)
                goto INSN_182A318D0
            endif

		    INSN_182A318CD:
		    ulong local33 = 0

		    INSN_182A318D0:
		    ulong local35 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local33, local35, 10000, local36) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182A31910:

		    if (item == 0)
                goto INSN_182A3197A
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_182A3197A
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_182A3197A:

		    if (item == 0)
                goto INSN_182A319EB
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_182A319EB
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_182A319EB:
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_182A31A34
            endif

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_182A31A34:
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_182A31A8F
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_182A31A8F:
		    return
		    throw new System.NullReferenceException()

		    INSN_182A31ACC:

		    INSN_182A31AEC:

		    INSN_182A31B0C:

		    INSN_182A31B2C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjdgbjhdic
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)

		if (constant1 == 0)
		endif
        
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

		if (local3 == 0)
            goto INSN_182A31308
        endif

		System.Boolean boolean = netBuffer.ReadBoolean()

		if (boolean == False)
            goto INSN_182A31308
        endif

		System.Int32 int32 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int32.
		this. = 0

		INSN_182A31308:

		if (local3 == 0)
            goto INSN_182A31360
        endif

		System.Boolean boolean2 = netBuffer.ReadBoolean()

		if (boolean2 == False)
            goto INSN_182A31360
        endif
		ulong local20 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local20, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_182A31360:

		if (local3 == 0)
            goto INSN_182A313AF
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_182A313AF
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.Rotation_Value = single2

		System.Single single3 = netBuffer.ReadFloat()
		this. = single3

		System.Single single4 = netBuffer.ReadFloat()
		this. = single4

		System.Single single5 = netBuffer.ReadFloat()
		this. = single5

		INSN_182A313AF:

		if (local3 == 0)
            goto INSN_182A3141D
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_182A3141D
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182A3141D:

		if (local3 == 0)
            goto INSN_182A31446
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_182A31446
        endif
		ulong local43 = 0

		System.Int32 int322 = netBuffer.ReadRangedInteger(local43, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int322

		INSN_182A31446:

		if ( == 0)
            goto INSN_182A3148B
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_182A3148B
        endif

		System.Single single6 = netBuffer.ReadFloat()
		this.Translation_Value = single6

		System.Single single7 = netBuffer.ReadFloat()
		this.Translation_Value.y = single7

		System.Single single8 = netBuffer.ReadFloat()
		this.Translation_Value.z = single8

		INSN_182A3148B:
		return


