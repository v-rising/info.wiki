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
                            goto INSN_1820B2334
                        endif
		            endif
                    
		            local23[0] = local23

		            if (local23 == 0)
                        goto INSN_1820B1F18
                    endif

		            if (local23 == 0)
                        goto INSN_1820B2354
                    endif

		            INSN_1820B1F18:
		            local23[1] = local23

		            if (local23 == 0)
                        goto INSN_1820B1F68
                    endif

		            if (local23 == 0)
                        goto INSN_1820B2374
                    endif

		            INSN_1820B1F68:
		            local23[2] = local23

		            if (local23 == 0)
                        goto INSN_1820B1FB8
                    endif

		            if (local23 == 0)
                        goto INSN_1820B2394
                    endif

		            INSN_1820B1FB8:
		            local23[3] = local23

		            System.String string = System.String.Format("Synced Float '(float)DayNightCycle_Cloudiness' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local23) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_1820B2026
                endif

		        if (dayNightCycle_Cloudiness <= 1)
                    goto INSN_1820B2029
                endif

		        INSN_1820B2026:

		        INSN_1820B2029:

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_1820B203D
                endif

		        if (local22 <= 1)
                    goto INSN_1820B2040
                endif

		        INSN_1820B203D:
		        ulong local32 = 0

		        INSN_1820B2040:
		        ulong local34 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local34, 1, local35) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_1820B22BF
            endif
		    System.Single dayNightCycle_DayDurationInSeconds = this.DayNightCycle_DayDurationInSeconds

		    if (dayNightCycle_DayDurationInSeconds <= 3600)
                goto INSN_1820B2250
            endif
		    System.Object[] local37 = new System.Object[4]

		    if (local37 == 0)
                goto INSN_1820B2102
            endif

		    if (local37 == 0)
                goto INSN_1820B23B4
            endif

		    INSN_1820B2102:
		    local37[0] = local37

		    if (local37 == 0)
                goto INSN_1820B2155
            endif

		    if (local37 == 0)
                goto INSN_1820B23DA
            endif

		    INSN_1820B2155:
		    local37[1] = local37

		    if (local37 == 0)
                goto INSN_1820B21A5
            endif

		    if (local37 == 0)
                goto INSN_1820B23FA
            endif

		    INSN_1820B21A5:
		    local37[2] = local37

		    if (local37 == 0)
                goto INSN_1820B21F5
            endif

		    if (local37 == 0)
                goto INSN_1820B241A
            endif

		    INSN_1820B21F5:
		    local37[3] = local37

		    System.String string2 = System.String.Format("Synced Float '(float)DayNightCycle_DayDurationInSeconds' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local37) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single dayNightCycle_DayDurationInSeconds2 = this.DayNightCycle_DayDurationInSeconds

		    INSN_1820B2250:
		    local39 = dayNightCycle_DayDurationInSeconds2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1820B2263
            endif

		    if (dayNightCycle_DayDurationInSeconds2 <= 3600)
                goto INSN_1820B2266
            endif

		    INSN_1820B2263:

		    INSN_1820B2266:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1820B227A
            endif

		    INSN_1820B227A:

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, -0.0078125, -0.0078125, 3600, local47) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1820B22BF:

		    if (item == 0)
                goto INSN_1820B22D2
            endif
		    System.Int32 dayNightCycle_NextBloodMoonDay = this.DayNightCycle_NextBloodMoonDay

		    netBuffer.Write(dayNightCycle_NextBloodMoonDay) //(Int32 source)

		    INSN_1820B22D2:
		    System.Boolean dayNightCycle_PlayerPvPEnabled = this.DayNightCycle_PlayerPvPEnabled

		    netBuffer.Write(dayNightCycle_PlayerPvPEnabled) //(Boolean value)

		    netBuffer.Write(-0.0078125) //(Double source)
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1820B2334:

		INSN_1820B2354:

		INSN_1820B2374:

		INSN_1820B2394:

		INSN_1820B23B4:

		INSN_1820B23DA:

		INSN_1820B23FA:

		INSN_1820B241A:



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
                goto INSN_1820B1BF5
            endif

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, -1, 3600, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.DayNightCycle_DayDurationInSeconds = single2

		    INSN_1820B1BF5:

		    if (boolean3 == False)
                goto INSN_1820B1C0C
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.DayNightCycle_NextBloodMoonDay = int32

		    INSN_1820B1C0C:

		    System.Boolean boolean6 = netBuffer.ReadBoolean()
		    this.DayNightCycle_PlayerPvPEnabled = boolean6

		    if (boolean4 == False)
                goto INSN_1820B1C32
            endif

		    System.Double double = netBuffer.ReadDouble()
		endif
        
		return


