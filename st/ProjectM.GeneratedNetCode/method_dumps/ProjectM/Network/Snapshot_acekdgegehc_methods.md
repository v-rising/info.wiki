Type: Snapshot_acekdgegehc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acekdgegehc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 10 = 10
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
		        ulong local18 = 0

		        if (local18 <= constant30)
		        endif
                
		        System.Object[] local19 = new System.Object[4]

		        if (local19 == 0)
                    goto INSN_1837FCA1C
                endif

		        if (local19 == 0)
                    goto INSN_1837FCD95
                endif

		        INSN_1837FCA1C:
		        local19[0] = local19

		        if (local19 == 0)
                    goto INSN_1837FCA6E
                endif

		        if (local19 == 0)
                    goto INSN_1837FCDB5
                endif

		        INSN_1837FCA6E:
		        local19[1] = local19

		        if (local19 == 0)
                    goto INSN_1837FCABE
                endif

		        if (local19 == 0)
                    goto INSN_1837FCDD5
                endif

		        INSN_1837FCABE:
		        local19[2] = local19

		        if (local19 == 0)
                    goto INSN_1837FCB0E
                endif

		        if (local19 == 0)
                    goto INSN_1837FCDF5
                endif

		        INSN_1837FCB0E:
		        local19[3] = local19

		        System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local19) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1837FCB80
                endif

		        INSN_1837FCB80:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1837FCB97
                endif

		        if (local18 <= 10000)
                    goto INSN_1837FCB9A
                endif

		        INSN_1837FCB97:
		        ulong local26 = 0

		        INSN_1837FCB9A:
		        ulong local28 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local26, local28, 10000, local29) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_1837FCC44
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1837FCC44
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_1837FCC44:

		    if (item == 0)
                goto INSN_1837FCCB5
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1837FCCB5
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1837FCCB5:

		    if (item == 0)
                goto INSN_1837FCCFD
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_1837FCCFD
            endif

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_1837FCCFD:
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_1837FCD58
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_1837FCD58:
		    return
		    throw new System.NullReferenceException()

		    INSN_1837FCD95:

		    INSN_1837FCDB5:

		    INSN_1837FCDD5:

		    INSN_1837FCDF5:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acekdgegehc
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
		        ulong local14 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local14, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.LifeTime_Duration = single
		    endif
            

		    if (local3 == 0)
                goto INSN_1837FC6BC
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1837FC6BC
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Rotation_Value = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this. = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this. = single4

		    System.Single single5 = netBuffer.ReadFloat()
		    this. = single5

		    INSN_1837FC6BC:

		    if (local3 == 0)
                goto INSN_1837FC72A
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_1837FC72A
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1837FC72A:

		    if (local3 == 0)
                goto INSN_1837FC753
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_1837FC753
            endif
		    ulong local37 = 0

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local37, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int32

		    INSN_1837FC753:

		    if (local3 == 0)
                goto INSN_1837FC793
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_1837FC793
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    this.Translation_Value = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single7

		    System.Single single8 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single8

		    INSN_1837FC793:
		    return


