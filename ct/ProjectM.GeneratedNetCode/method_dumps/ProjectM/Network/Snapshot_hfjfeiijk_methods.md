Type: Snapshot_hfjfeiijk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hfjfeiijk
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 7 = 7
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 1) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 2 = 2

		    [instruction error - managed method being called is null]
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)
		        System.Single dayNightCycle_Cloudiness = this.DayNightCycle_Cloudiness
		        ulong local22 = 0

		        if (local22 <= dayNightCycle_Cloudiness)

		            if (dayNightCycle_Cloudiness > 1)
		            endif
                    
		            System.Object[] local23 = new System.Object[4]

		            if (local23 != 0)

		                if (local23 == 0)
                            goto INSN_183C888F4
                        endif
		            endif
                    
		            local23[0] = local23

		            if (local23 == 0)
                        goto INSN_183C884D8
                    endif

		            if (local23 == 0)
                        goto INSN_183C88914
                    endif

		            INSN_183C884D8:
		            local23[1] = local23

		            if (local23 == 0)
                        goto INSN_183C88528
                    endif

		            if (local23 == 0)
                        goto INSN_183C88934
                    endif

		            INSN_183C88528:
		            local23[2] = local23

		            if (local23 == 0)
                        goto INSN_183C88578
                    endif

		            if (local23 == 0)
                        goto INSN_183C88954
                    endif

		            INSN_183C88578:
		            local23[3] = local23

		            System.String string = System.String.Format("Synced Float '(float)DayNightCycle_Cloudiness' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local23) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_183C885E6
                endif

		        if (dayNightCycle_Cloudiness <= 1)
                    goto INSN_183C885E9
                endif

		        INSN_183C885E6:

		        INSN_183C885E9:

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_183C885FD
                endif

		        if (local22 <= 1)
                    goto INSN_183C88600
                endif

		        INSN_183C885FD:
		        ulong local32 = 0

		        INSN_183C88600:
		        ulong local34 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local34, 1, local35) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_183C8887F
            endif
		    System.Single dayNightCycle_DayDurationInSeconds = this.DayNightCycle_DayDurationInSeconds

		    if (dayNightCycle_DayDurationInSeconds <= 3600)
                goto INSN_183C88810
            endif
		    System.Object[] local37 = new System.Object[4]

		    if (local37 == 0)
                goto INSN_183C886C2
            endif

		    if (local37 == 0)
                goto INSN_183C88974
            endif

		    INSN_183C886C2:
		    local37[0] = local37

		    if (local37 == 0)
                goto INSN_183C88715
            endif

		    if (local37 == 0)
                goto INSN_183C8899A
            endif

		    INSN_183C88715:
		    local37[1] = local37

		    if (local37 == 0)
                goto INSN_183C88765
            endif

		    if (local37 == 0)
                goto INSN_183C889BA
            endif

		    INSN_183C88765:
		    local37[2] = local37

		    if (local37 == 0)
                goto INSN_183C887B5
            endif

		    if (local37 == 0)
                goto INSN_183C889DA
            endif

		    INSN_183C887B5:
		    local37[3] = local37

		    System.String string2 = System.String.Format("Synced Float '(float)DayNightCycle_DayDurationInSeconds' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local37) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single dayNightCycle_DayDurationInSeconds2 = this.DayNightCycle_DayDurationInSeconds

		    INSN_183C88810:
		    local39 = dayNightCycle_DayDurationInSeconds2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183C88823
            endif

		    if (dayNightCycle_DayDurationInSeconds2 <= 3600)
                goto INSN_183C88826
            endif

		    INSN_183C88823:

		    INSN_183C88826:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183C8883A
            endif

		    INSN_183C8883A:

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, -0.0078125, -0.0078125, 3600, local47) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183C8887F:

		    if (item == 0)
                goto INSN_183C88892
            endif
		    System.Int32 dayNightCycle_NextBloodMoonDay = this.DayNightCycle_NextBloodMoonDay

		    netBuffer.Write(dayNightCycle_NextBloodMoonDay) //(Int32 source)

		    INSN_183C88892:
		    System.Boolean dayNightCycle_PlayerPvPEnabled = this.DayNightCycle_PlayerPvPEnabled

		    netBuffer.Write(dayNightCycle_PlayerPvPEnabled) //(Boolean value)

		    netBuffer.Write(-0.0078125) //(Double source)
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_183C888F4:

		INSN_183C88914:

		INSN_183C88934:

		INSN_183C88954:

		INSN_183C88974:

		INSN_183C8899A:

		INSN_183C889BA:

		INSN_183C889DA:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hfjfeiijk
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 1) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()
		    this.DayNightCycle_CastlePvPEnabled = boolean5

		    if (boolean != False)
		        ulong local18 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local18, 1, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.DayNightCycle_Cloudiness = single
		    endif
            

		    if (boolean2 == False)
                goto INSN_183C881B5
            endif

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, -1, 3600, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.DayNightCycle_DayDurationInSeconds = single2

		    INSN_183C881B5:

		    if (boolean3 == False)
                goto INSN_183C881CC
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.DayNightCycle_NextBloodMoonDay = int32

		    INSN_183C881CC:

		    System.Boolean boolean6 = netBuffer.ReadBoolean()
		    this.DayNightCycle_PlayerPvPEnabled = boolean6

		    if (boolean4 == False)
                goto INSN_183C881F2
            endif

		    System.Double double = netBuffer.ReadDouble()
		endif
        
		return


