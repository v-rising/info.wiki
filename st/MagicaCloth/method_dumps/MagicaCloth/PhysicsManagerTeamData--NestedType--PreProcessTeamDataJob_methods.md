Type: PreProcessTeamDataJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData/PreProcessTeamDataJob
	System.Void Execute(System.Int32 teamId)
		ulong local2 = 0
		System.Int64 local3 = 172
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerTeamData/TeamData> local4 = this.teamData
		System.Int64 local5 = teamId * 228
		local4 += local5



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData/PreProcessTeamDataJob
	System.Void UpdateTime(MagicaCloth.PhysicsManagerTeamData/TeamData& tdata, System.Boolean reset, System.Single dtime)
		ulong local4 = 0
		tdata.updateCount = local4

		if (tdata.flag > 256)
		else
		    System.Single timeScale = tdata.timeScale
		    System.Single local7 = timeScale * this.globalTimeScale
		endif
        
		tdata.time = local7
		System.Single updateDeltaTime = this.updateDeltaTime
		tdata.addTime = local7
		System.Int32 updateCount = tdata.updateCount
		updateCount += 1
		tdata.updateCount = updateCount

		if (local7 >= updateDeltaTime)
            goto INSN_182082DC0
        endif

		if (reset == False)
            goto INSN_182082DF7
        endif

		if (tdata.flag > 128)
            goto INSN_182082DF1
        endif
		System.Int32 1 = 1

		System.Int32 int32 = UnityEngine.Mathf.Max(local4, 1) //(Int32 a, Int32 b)

		INSN_182082DF1:
		System.Single time = tdata.time
		tdata.oldTime = time

		INSN_182082DF7:
		tdata.nowTime = local7
		if (int32 >= this.maxUpdateCount) System.Int32 local13 = this.maxUpdateCount
		tdata.updateCount = local13
		System.Single time2 = tdata.time
		System.Single local15 = updateDeltaTime * this.updateDeltaTime
		tdata.startTime = time2
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerTeamData/PreProcessTeamDataJob
	System.Void Wind(MagicaCloth.PhysicsManagerTeamData/TeamData& tdata, Unity.Mathematics.float3 pos)
		System.Single forceWindInfluence = tdata.forceWindInfluence
		System.Single local8 = forceWindInfluence * 0.1
		System.Single local10 =  * 0.1

		System.Single single = Unity.Mathematics.noise.snoise()
		System.Int32 directionalWindId = this.directionalWindId

		System.Boolean isActive = directionalWindId.IsActive()

		if (isActive != False)
		    System.Single local17 = single * tdata.forceWindRandomScale

		    [instruction error - managed method being called is null]

		    if (isActive == False)

		        if (local17 > -1)
		        endif
                
		    endif
            
		endif
        
		tdata.externalForce.z = isActive
		return


