Type: MagicaPhysicsManager


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	MagicaCloth.UpdateTimeManager/UpdateCount get_UpdatePerSeccond()
		MagicaCloth.UpdateTimeManager updateTime = this.updateTime
		MagicaCloth.UpdateTimeManager/UpdateCount updatePerSeccond = updateTime.updatePerSeccond
		return updatePerSeccond
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void set_UpdatePerSeccond(MagicaCloth.UpdateTimeManager/UpdateCount value)
		MagicaCloth.UpdateTimeManager updateTime = this.updateTime
		updateTime.updatePerSeccond = value
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	MagicaCloth.UpdateTimeManager/UpdateMode get_UpdateMode()
		MagicaCloth.UpdateTimeManager updateTime = this.updateTime
		MagicaCloth.UpdateTimeManager/UpdateMode updateMode = updateTime.updateMode
		return updateMode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void set_UpdateMode(MagicaCloth.UpdateTimeManager/UpdateMode value)
		MagicaCloth.UpdateTimeManager updateTime = this.updateTime
		updateTime.updateMode = value
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void SetGlobalTimeScale(System.Single timeScale)
		MagicaCloth.UpdateTimeManager updateTime = this.updateTime

		System.Single single = UnityEngine.Mathf.Clamp01(timeScale) //(Single value)
		timeScale = single

		updateTime.TimeScale = timeScale
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Single GetGlobalTimeScale()
		MagicaCloth.UpdateTimeManager updateTime = this.updateTime
		System.Single timeScale = updateTime.timeScale
		return timeScale
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Single get_FuturePredictionRate()
		MagicaCloth.UpdateTimeManager updateTime = this.updateTime
		System.Single futurePredictionRate = updateTime.futurePredictionRate
		return futurePredictionRate
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void set_FuturePredictionRate(System.Single value)
		MagicaCloth.UpdateTimeManager updateTime = this.updateTime

		updateTime.FuturePredictionRate = value
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	MagicaCloth.UpdateTimeManager get_UpdateTime()
		MagicaCloth.UpdateTimeManager updateTime = this.updateTime
		return updateTime



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	MagicaCloth.PhysicsManagerParticleData get_Particle()
		MagicaCloth.PhysicsManagerParticleData particle = this.particle
		particle.manager = this
		MagicaCloth.PhysicsManagerParticleData particle2 = this.particle
		return particle2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	MagicaCloth.PhysicsManagerBoneData get_Bone()
		MagicaCloth.PhysicsManagerBoneData bone = this.bone
		bone.manager = this
		MagicaCloth.PhysicsManagerBoneData bone2 = this.bone
		return bone2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	MagicaCloth.PhysicsManagerMeshData get_Mesh()
		MagicaCloth.PhysicsManagerMeshData mesh = this.mesh
		mesh.manager = this
		MagicaCloth.PhysicsManagerMeshData mesh2 = this.mesh
		return mesh2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	MagicaCloth.PhysicsManagerTeamData get_Team()
		MagicaCloth.PhysicsManagerTeamData team = this.team
		team.manager = this
		MagicaCloth.PhysicsManagerTeamData team2 = this.team
		return team2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	MagicaCloth.PhysicsManagerWindData get_Wind()
		MagicaCloth.PhysicsManagerWindData wind = this.wind
		wind.manager = this
		MagicaCloth.PhysicsManagerWindData wind2 = this.wind
		return wind2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	MagicaCloth.PhysicsManagerComponent get_Component()
		MagicaCloth.PhysicsManagerComponent component = this.component
		component.manager = this
		MagicaCloth.PhysicsManagerComponent component2 = this.component
		return component2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	MagicaCloth.PhysicsManagerCompute get_Compute()
		MagicaCloth.PhysicsManagerCompute compute = this.compute
		compute.manager = this
		MagicaCloth.PhysicsManagerCompute compute2 = this.compute
		return compute2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Boolean get_IsDelay()
		System.Boolean useDelay = this.useDelay
		return useDelay



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Boolean get_IsActive()
		System.Boolean isActive = this.isActive
		return isActive



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void set_IsActive(System.Boolean value)

		base.enabled = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void Awake()

		base.Awake()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void InitSingleton()
		MagicaCloth.PhysicsManagerComponent component = this.component
		component.manager = this
		MagicaCloth.PhysicsManagerComponent component2 = this.component

		component2.Create()
		MagicaCloth.PhysicsManagerParticleData particle = this.particle
		particle.manager = this
		MagicaCloth.PhysicsManagerParticleData particle2 = this.particle

		particle2.Create()
		MagicaCloth.PhysicsManagerBoneData bone = this.bone
		bone.manager = this
		MagicaCloth.PhysicsManagerBoneData bone2 = this.bone

		bone2.Create()
		MagicaCloth.PhysicsManagerMeshData mesh = this.mesh
		mesh.manager = this
		MagicaCloth.PhysicsManagerMeshData mesh2 = this.mesh

		mesh2.Create()
		MagicaCloth.PhysicsManagerTeamData team = this.team
		team.manager = this
		MagicaCloth.PhysicsManagerTeamData team2 = this.team

		team2.Create()
		MagicaCloth.PhysicsManagerWindData wind = this.wind
		wind.manager = this
		MagicaCloth.PhysicsManagerWindData wind2 = this.wind

		wind2.Create()
		MagicaCloth.PhysicsManagerCompute compute = this.compute
		compute.manager = this
		MagicaCloth.PhysicsManagerCompute compute2 = this.compute

		compute2.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void DuplicateDetection(MagicaCloth.MagicaPhysicsManager duplicate)
		MagicaCloth.UpdateTimeManager updateTime = duplicate.updateTime
		MagicaCloth.UpdateTimeManager updateTime2 = this.updateTime
		MagicaCloth.UpdateTimeManager/UpdateMode updateMode = updateTime.updateMode
		updateTime2.updateMode = updateMode
		MagicaCloth.UpdateTimeManager updateTime3 = duplicate.updateTime
		MagicaCloth.UpdateTimeManager updateTime4 = this.updateTime
		MagicaCloth.UpdateTimeManager/UpdateCount updatePerSeccond = updateTime3.updatePerSeccond
		updateTime4.updatePerSeccond = updatePerSeccond
		MagicaCloth.UpdateTimeManager updateTime5 = duplicate.updateTime
		MagicaCloth.UpdateTimeManager updateTime6 = this.updateTime
		System.Single futurePredictionRate = updateTime5.futurePredictionRate

		updateTime6.FuturePredictionRate = futurePredictionRate
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void OnEnable()

		if (this.isActive == False)
		    this.isActive = True
		    MagicaCloth.PhysicsManagerComponent component = this.component
		    component.manager = this
		    MagicaCloth.PhysicsManagerComponent component2 = this.component

		    component2.UpdateComponentStatus()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void OnDisable()

		if (this.isActive != False)
		    this.isActive = False
		    MagicaCloth.PhysicsManagerComponent component = this.component
		    component.manager = this
		    MagicaCloth.PhysicsManagerComponent component2 = this.component

		    component2.UpdateComponentStatus()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void Update()

		if (this.updatePlayerLoop == False)

		    UnityEngine.LowLevel.PlayerLoopSystem currentPlayerLoop = UnityEngine.LowLevel.PlayerLoop.GetCurrentPlayerLoop()
		    UnityEngine.LowLevel.PlayerLoopSystem/UpdateFunction updateDelegate = currentPlayerLoop.updateDelegate

		    System.Boolean boolean = MagicaCloth.MagicaPhysicsManager.CheckRegist()

		    if (boolean == False)

		        MagicaCloth.MagicaPhysicsManager.SetCustomGameLoop()

		        UnityEngine.LowLevel.PlayerLoop.SetPlayerLoop()
		    endif
            
		    this.updatePlayerLoop = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void FixedUpdate()

		if (this.isActive != False)
		    MagicaCloth.UpdateTimeManager updateTime = this.updateTime

		    updateTime.AddFixedUpdateCount()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void OnDestroy()
		MagicaCloth.PhysicsManagerCompute compute = this.compute
		compute.manager = this
		MagicaCloth.PhysicsManagerCompute compute2 = this.compute

		compute2.Dispose()
		MagicaCloth.PhysicsManagerWindData wind = this.wind
		wind.manager = this
		MagicaCloth.PhysicsManagerWindData wind2 = this.wind

		wind2.Dispose()
		MagicaCloth.PhysicsManagerTeamData team = this.team
		team.manager = this
		MagicaCloth.PhysicsManagerTeamData team2 = this.team

		team2.Dispose()
		MagicaCloth.PhysicsManagerMeshData mesh = this.mesh
		mesh.manager = this
		MagicaCloth.PhysicsManagerMeshData mesh2 = this.mesh

		mesh2.Dispose()
		MagicaCloth.PhysicsManagerBoneData bone = this.bone
		bone.manager = this
		MagicaCloth.PhysicsManagerBoneData bone2 = this.bone

		bone2.Dispose()
		MagicaCloth.PhysicsManagerParticleData particle = this.particle
		particle.manager = this
		MagicaCloth.PhysicsManagerParticleData particle2 = this.particle

		particle2.Dispose()
		MagicaCloth.PhysicsManagerComponent component = this.component
		component.manager = this
		MagicaCloth.PhysicsManagerComponent component2 = this.component

		component2.Dispose()

		base.OnDestroy()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void AfterEarlyUpdate()
		MagicaCloth.PhysicsManagerTeamData team = this.team
		team.manager = this
		MagicaCloth.PhysicsManagerTeamData team2 = this.team

		team2.EarlyUpdateTeamAlways()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void AfterFixedUpdate()
		MagicaCloth.PhysicsManagerTeamData team = this.team
		team.manager = this
		MagicaCloth.PhysicsManagerTeamData team2 = this.team

		if (team2.activeTeamCount > 0)
		    team2.manager = this
		    MagicaCloth.PhysicsManagerTeamData team3 = this.team

		    if (team3.physicsUpdateCount > 0)
		        MagicaCloth.PhysicsManagerCompute compute = this.compute
		        compute.manager = this
		        MagicaCloth.PhysicsManagerCompute compute2 = this.compute

		        compute2.InitJob()
		        MagicaCloth.PhysicsManagerCompute compute3 = this.compute
		        compute3.manager = this
		        MagicaCloth.PhysicsManagerCompute compute4 = this.compute
		        System.Int32 1 = 1

		        compute4.UpdateRestoreBone(1) //(TeamUpdateMode updateMode)
		        MagicaCloth.PhysicsManagerCompute compute5 = this.compute
		        compute5.manager = this
		        MagicaCloth.PhysicsManagerCompute compute6 = this.compute

		        compute6.CompleteJob()
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void AfterUpdate()
		MagicaCloth.PhysicsManagerTeamData team = this.team
		team.manager = this
		MagicaCloth.PhysicsManagerTeamData team2 = this.team

		if (team2.activeTeamCount > 0)
		    team2.manager = this
		    MagicaCloth.PhysicsManagerTeamData team3 = this.team

		    if (team3.normalUpdateCount > 0)
		        MagicaCloth.PhysicsManagerCompute compute = this.compute
		        compute.manager = this
		        MagicaCloth.PhysicsManagerCompute compute2 = this.compute

		        compute2.InitJob()
		        MagicaCloth.PhysicsManagerCompute compute3 = this.compute
		        compute3.manager = this
		        MagicaCloth.PhysicsManagerCompute compute4 = this.compute
		        ulong local10 = 0

		        compute4.UpdateRestoreBone(local10) //(TeamUpdateMode updateMode)
		        MagicaCloth.PhysicsManagerCompute compute5 = this.compute
		        compute5.manager = this
		        MagicaCloth.PhysicsManagerCompute compute6 = this.compute

		        compute6.CompleteJob()
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void AfterLateUpdate()
		System.Boolean useDelay = this.useDelay
		MagicaCloth.UpdateTimeManager updateTime = this.updateTime

		System.Boolean isDelay = updateTime.IsDelay

		if (useDelay != isDelay)

		    if (this.useDelay == False)
		        MagicaCloth.PhysicsManagerCompute compute = this.compute
		        compute.manager = this
		        MagicaCloth.PhysicsManagerCompute compute2 = this.compute

		        compute2.UpdateSwapBuffer()
		        MagicaCloth.PhysicsManagerCompute compute3 = this.compute
		        compute3.manager = this
		        MagicaCloth.PhysicsManagerCompute compute4 = this.compute

		        compute4.UpdateSyncBuffer()
		    endif
            
		    MagicaCloth.UpdateTimeManager updateTime2 = this.updateTime

		    System.Boolean isDelay2 = updateTime2.IsDelay
		    this.useDelay = isDelay2
		endif
        
		MagicaCloth.PhysicsManagerComponent component = this.component
		component.manager = this
		MagicaCloth.PhysicsManagerComponent component2 = this.component

		component2.DataUpdateParticleComponent()

		if (this.useDelay != False)
            goto INSN_183D3AE36
        endif
		MagicaCloth.PhysicsManagerPreUpdateEvent onPreUpdate = this.OnPreUpdate

		onPreUpdate.Invoke()
		MagicaCloth.PhysicsManagerCompute compute5 = this.compute
		compute5.manager = this
		MagicaCloth.PhysicsManagerCompute compute6 = this.compute

		compute6.UpdateTeamAlways()
		MagicaCloth.PhysicsManagerCompute compute7 = this.compute
		compute7.manager = this
		MagicaCloth.PhysicsManagerCompute compute8 = this.compute

		compute8.UpdateReadBoneScale()
		MagicaCloth.PhysicsManagerCompute compute9 = this.compute
		compute9.manager = this
		MagicaCloth.PhysicsManagerCompute compute10 = this.compute

		compute10.InitJob()
		MagicaCloth.PhysicsManagerCompute compute11 = this.compute
		compute11.manager = this
		MagicaCloth.PhysicsManagerCompute compute12 = this.compute

		compute12.UpdateReadBone()
		MagicaCloth.PhysicsManagerCompute compute13 = this.compute
		compute13.manager = this
		MagicaCloth.PhysicsManagerCompute compute14 = this.compute
		MagicaCloth.UpdateTimeManager updateTime3 = this.updateTime

		compute14.UpdateStartSimulation(updateTime3) //(UpdateTimeManager update)
		MagicaCloth.PhysicsManagerCompute compute15 = this.compute
		compute15.manager = this
		MagicaCloth.PhysicsManagerCompute compute16 = this.compute

		compute16.UpdateWriteBone()
		MagicaCloth.PhysicsManagerCompute compute17 = this.compute
		compute17.manager = this
		MagicaCloth.PhysicsManagerCompute compute18 = this.compute

		compute18.UpdateCompleteSimulation()
		MagicaCloth.PhysicsManagerCompute compute19 = this.compute
		compute19.manager = this
		MagicaCloth.PhysicsManagerCompute compute20 = this.compute

		compute20.UpdateWriteMesh()
		MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate = this.OnPostUpdate

		onPostUpdate.Invoke()

		INSN_183D3AE36:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void PostLateUpdate()

		if (this.useDelay != False)
		    MagicaCloth.PhysicsManagerPreUpdateEvent onPreUpdate = this.OnPreUpdate

		    onPreUpdate.Invoke()
		    MagicaCloth.PhysicsManagerCompute compute = this.compute
		    compute.manager = this
		    MagicaCloth.PhysicsManagerCompute compute2 = this.compute

		    compute2.UpdateTeamAlways()
		    MagicaCloth.PhysicsManagerCompute compute3 = this.compute
		    compute3.manager = this
		    MagicaCloth.PhysicsManagerCompute compute4 = this.compute

		    compute4.UpdateReadBoneScale()
		    MagicaCloth.PhysicsManagerCompute compute5 = this.compute
		    compute5.manager = this
		    MagicaCloth.PhysicsManagerCompute compute6 = this.compute

		    compute6.InitJob()
		    MagicaCloth.PhysicsManagerCompute compute7 = this.compute
		    compute7.manager = this
		    MagicaCloth.PhysicsManagerCompute compute8 = this.compute

		    compute8.UpdateReadWriteBone()
		    MagicaCloth.PhysicsManagerCompute compute9 = this.compute
		    compute9.manager = this
		    MagicaCloth.PhysicsManagerCompute compute10 = this.compute
		    MagicaCloth.UpdateTimeManager updateTime = this.updateTime

		    compute10.UpdateStartSimulation(updateTime) //(UpdateTimeManager update)
		    MagicaCloth.PhysicsManagerCompute compute11 = this.compute
		    compute11.manager = this
		    MagicaCloth.PhysicsManagerCompute compute12 = this.compute

		    compute12.ScheduleJob()
		    MagicaCloth.PhysicsManagerCompute compute13 = this.compute
		    compute13.manager = this
		    MagicaCloth.PhysicsManagerCompute compute14 = this.compute

		    compute14.UpdateWriteMesh()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void AfterRendering()

		if (this.useDelay != False)
		    MagicaCloth.PhysicsManagerCompute compute = this.compute
		    compute.manager = this
		    MagicaCloth.PhysicsManagerCompute compute2 = this.compute

		    compute2.UpdateCompleteSimulation()
		    MagicaCloth.PhysicsManagerCompute compute3 = this.compute
		    compute3.manager = this
		    MagicaCloth.PhysicsManagerCompute compute4 = this.compute

		    compute4.UpdateSwapBuffer()
		    MagicaCloth.PhysicsManagerCompute compute5 = this.compute
		    compute5.manager = this
		    MagicaCloth.PhysicsManagerCompute compute6 = this.compute

		    compute6.UpdateSyncBuffer()
		    MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate = this.OnPostUpdate

		    onPostUpdate.Invoke()
		endif
        
		MagicaCloth.UpdateTimeManager updateTime = this.updateTime

		updateTime.ResetFixedUpdateCount()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void BeginUpdate()
		MagicaCloth.PhysicsManagerTeamData team = this.team
		team.manager = this
		MagicaCloth.PhysicsManagerTeamData team2 = this.team

		team2.EarlyUpdateTeamAlways()
		MagicaCloth.PhysicsManagerTeamData team3 = this.team
		team3.manager = this
		MagicaCloth.PhysicsManagerTeamData team4 = this.team

		if (team4.activeTeamCount > 0)
		    team4.manager = this
		    MagicaCloth.PhysicsManagerTeamData team5 = this.team

		    if (team5.physicsUpdateCount > 0)
		        MagicaCloth.PhysicsManagerCompute compute = this.compute
		        compute.manager = this
		        MagicaCloth.PhysicsManagerCompute compute2 = this.compute

		        compute2.InitJob()
		        MagicaCloth.PhysicsManagerCompute compute3 = this.compute
		        compute3.manager = this
		        MagicaCloth.PhysicsManagerCompute compute4 = this.compute
		        System.Int32 1 = 1

		        compute4.UpdateRestoreBone(1) //(TeamUpdateMode updateMode)
		        MagicaCloth.PhysicsManagerCompute compute5 = this.compute
		        compute5.manager = this
		        MagicaCloth.PhysicsManagerCompute compute6 = this.compute

		        compute6.CompleteJob()
		    endif
            
		    team4.manager = this
		    MagicaCloth.PhysicsManagerTeamData team6 = this.team

		    if (team6.activeTeamCount <= 0)
                goto INSN_183D3B279
            endif
		    team6.manager = this
		    MagicaCloth.PhysicsManagerTeamData team7 = this.team

		    if (team7.normalUpdateCount <= 0)
                goto INSN_183D3B279
            endif
		    MagicaCloth.PhysicsManagerCompute compute7 = this.compute
		    compute7.manager = this
		    MagicaCloth.PhysicsManagerCompute compute8 = this.compute

		    compute8.InitJob()
		    MagicaCloth.PhysicsManagerCompute compute9 = this.compute
		    compute9.manager = this
		    MagicaCloth.PhysicsManagerCompute compute10 = this.compute
		    ulong local25 = 0

		    compute10.UpdateRestoreBone(local25) //(TeamUpdateMode updateMode)
		    MagicaCloth.PhysicsManagerCompute compute11 = this.compute
		    compute11.manager = this
		    MagicaCloth.PhysicsManagerCompute compute12 = this.compute

		    compute12.CompleteJob()

		    INSN_183D3B279:
		    MagicaCloth.UpdateTimeManager updateTime = this.updateTime
		    System.Boolean useDelay = this.useDelay

		    System.Boolean isDelay = updateTime.IsDelay

		    if (useDelay == isDelay)
                goto INSN_183D3B313
            endif

		    if (this.useDelay != False)
                goto INSN_183D3B2FC
            endif
		    MagicaCloth.PhysicsManagerCompute compute13 = this.compute
		    compute13.manager = this
		    MagicaCloth.PhysicsManagerCompute compute14 = this.compute

		    compute14.UpdateSwapBuffer()
		    MagicaCloth.PhysicsManagerCompute compute15 = this.compute
		    compute15.manager = this
		    MagicaCloth.PhysicsManagerCompute compute16 = this.compute

		    compute16.UpdateSyncBuffer()

		    INSN_183D3B2FC:
		    MagicaCloth.UpdateTimeManager updateTime2 = this.updateTime

		    System.Boolean isDelay2 = updateTime2.IsDelay
		    this.useDelay = isDelay2

		    INSN_183D3B313:
		    MagicaCloth.PhysicsManagerComponent component = this.component
		    component.manager = this
		    MagicaCloth.PhysicsManagerComponent component2 = this.component

		    component2.DataUpdateParticleComponent()

		    if (this.useDelay != False)
                goto INSN_183D3B43E
            endif
		    MagicaCloth.PhysicsManagerPreUpdateEvent onPreUpdate = this.OnPreUpdate

		    onPreUpdate.Invoke()
		    MagicaCloth.PhysicsManagerCompute compute17 = this.compute
		    compute17.manager = this
		    MagicaCloth.PhysicsManagerCompute compute18 = this.compute

		    compute18.UpdateTeamAlways()
		    MagicaCloth.PhysicsManagerCompute compute19 = this.compute
		    compute19.manager = this
		    MagicaCloth.PhysicsManagerCompute compute20 = this.compute

		    compute20.UpdateReadBoneScale()
		    MagicaCloth.PhysicsManagerCompute compute21 = this.compute
		    compute21.manager = this
		    MagicaCloth.PhysicsManagerCompute compute22 = this.compute

		    compute22.InitJob()
		    MagicaCloth.PhysicsManagerCompute compute23 = this.compute
		    compute23.manager = this
		    MagicaCloth.PhysicsManagerCompute compute24 = this.compute

		    compute24.UpdateReadBone()
		    MagicaCloth.PhysicsManagerCompute compute25 = this.compute
		    compute25.manager = this
		    MagicaCloth.PhysicsManagerCompute compute26 = this.compute
		    MagicaCloth.UpdateTimeManager updateTime3 = this.updateTime

		    compute26.UpdateStartSimulation(updateTime3) //(UpdateTimeManager update)

		    INSN_183D3B43E:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void EndUpdate()
		MagicaCloth.PhysicsManagerCompute compute = this.compute
		compute.manager = this
		MagicaCloth.PhysicsManagerCompute compute2 = this.compute

		compute2.UpdateWriteBone()
		System.Boolean useDelay = this.useDelay

		if (useDelay == False)
		    MagicaCloth.PhysicsManagerCompute compute3 = this.compute
		    compute3.manager = this
		    MagicaCloth.PhysicsManagerCompute compute4 = this.compute

		    compute4.UpdateCompleteSimulation()
		    MagicaCloth.PhysicsManagerCompute compute5 = this.compute
		    compute5.manager = this
		    MagicaCloth.PhysicsManagerCompute compute6 = this.compute

		    compute6.UpdateWriteMesh()
		    MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate = this.OnPostUpdate

		    onPostUpdate.Invoke()
		    System.Boolean useDelay2 = this.useDelay

		    if (useDelay2 == False)
                goto INSN_183D3B89B
            endif
		endif
        
		MagicaCloth.PhysicsManagerPreUpdateEvent onPreUpdate = this.OnPreUpdate

		onPreUpdate.Invoke()
		MagicaCloth.PhysicsManagerCompute compute7 = this.compute
		compute7.manager = this
		MagicaCloth.PhysicsManagerCompute compute8 = this.compute

		compute8.UpdateTeamAlways()
		MagicaCloth.PhysicsManagerCompute compute9 = this.compute
		compute9.manager = this
		MagicaCloth.PhysicsManagerCompute compute10 = this.compute

		compute10.InitJob()
		MagicaCloth.PhysicsManagerCompute compute11 = this.compute
		compute11.manager = this
		MagicaCloth.PhysicsManagerCompute compute12 = this.compute

		compute12.UpdateReadWriteBone()
		MagicaCloth.PhysicsManagerCompute compute13 = this.compute
		compute13.manager = this
		MagicaCloth.PhysicsManagerCompute compute14 = this.compute
		MagicaCloth.UpdateTimeManager updateTime = this.updateTime

		compute14.UpdateStartSimulation(updateTime) //(UpdateTimeManager update)
		MagicaCloth.PhysicsManagerCompute compute15 = this.compute
		compute15.manager = this
		MagicaCloth.PhysicsManagerCompute compute16 = this.compute

		compute16.ScheduleJob()
		MagicaCloth.PhysicsManagerCompute compute17 = this.compute
		compute17.manager = this
		MagicaCloth.PhysicsManagerCompute compute18 = this.compute

		compute18.UpdateWriteMesh()
		return

		INSN_183D3B89B:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	static System.Void Init()

		MagicaCloth.CreateSingleton`1.InitMember()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	static System.Void InitCustomGameLoop()

		UnityEngine.LowLevel.PlayerLoopSystem currentPlayerLoop = UnityEngine.LowLevel.PlayerLoop.GetCurrentPlayerLoop()
		UnityEngine.LowLevel.PlayerLoopSystem/UpdateFunction updateDelegate = currentPlayerLoop.updateDelegate

		System.Boolean boolean = MagicaCloth.MagicaPhysicsManager.CheckRegist()

		if (boolean == False)

		    MagicaCloth.MagicaPhysicsManager.SetCustomGameLoop()

		    UnityEngine.LowLevel.PlayerLoop.SetPlayerLoop()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	static System.Void SetCustomGameLoop(UnityEngine.LowLevel.PlayerLoopSystem& playerLoop)
		ulong local1 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MagicaPhysicsManager' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		UnityEngine.LowLevel.PlayerLoopSystem/UpdateFunction <>9__63_2 = MagicaCloth.MagicaPhysicsManager/<>c.<>9__63_2

		if (<>9__63_2 == 0)
		    MagicaCloth.MagicaPhysicsManager/<>c <>c = MagicaCloth.MagicaPhysicsManager/<>c.<>9
		    UnityEngine.LowLevel.PlayerLoopSystem/UpdateFunction updateFunction = new UnityEngine.LowLevel.PlayerLoopSystem/UpdateFunction()

		    updateFunction..ctor(<>c, {'<SetCustomGameLoop>b__63_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    MagicaCloth.MagicaPhysicsManager/<>c.<>9 = updateFunction
		endif
        
		UnityEngine.LowLevel.PlayerLoopSystem[] subSystemList = playerLoop.subSystemList
		System.Predicate`1<UnityEngine.LowLevel.PlayerLoopSystem> <>9__63_0 = MagicaCloth.MagicaPhysicsManager/<>c.<>9__63_0

		if (<>9__63_0 != 0)
            goto INSN_183D3C1D9
        endif
		MagicaCloth.MagicaPhysicsManager/<>c <>c2 = MagicaCloth.MagicaPhysicsManager/<>c.<>9
		System.Predicate`1<UnityEngine.LowLevel.PlayerLoopSystem> predicate = new System.Predicate`1<UnityEngine.LowLevel.PlayerLoopSystem>()

		predicate..ctor(<>c2, {'<SetCustomGameLoop>b__63_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		MagicaCloth.MagicaPhysicsManager/<>c.<>9 = predicate

		INSN_183D3C1D9:

		System.Int32 int32 = System.Array.FindIndex<UnityEngine.LowLevel.PlayerLoopSystem>()
		UnityEngine.LowLevel.PlayerLoopSystem[] subSystemList2 = playerLoop.subSystemList
		UnityEngine.LowLevel.PlayerLoopSystem playerLoopSystem = subSystemList2[int32]
		UnityEngine.LowLevel.PlayerLoopSystem playerLoopSystem2 = subSystemList2[int32]
		System.Collections.Generic.List`1<UnityEngine.LowLevel.PlayerLoopSystem> list = new System.Collections.Generic.List`1<UnityEngine.LowLevel.PlayerLoopSystem>()

		list..ctor()
		System.Predicate`1<UnityEngine.LowLevel.PlayerLoopSystem> <>9__63_1 = MagicaCloth.MagicaPhysicsManager/<>c.<>9__63_1

		if (<>9__63_1 != 0)
            goto INSN_183D3C317
        endif
		MagicaCloth.MagicaPhysicsManager/<>c <>c3 = MagicaCloth.MagicaPhysicsManager/<>c.<>9
		System.Predicate`1<UnityEngine.LowLevel.PlayerLoopSystem> predicate2 = new System.Predicate`1<UnityEngine.LowLevel.PlayerLoopSystem>()

		predicate2..ctor(<>c3, {'<SetCustomGameLoop>b__63_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		MagicaCloth.MagicaPhysicsManager/<>c.<>9 = predicate2

		INSN_183D3C317:

		System.Int32 int322 = list.FindIndex(predicate2) //(Predicate`1 match)
		System.Int32 local21 = int322 + 1

		list.Insert()

		UnityEngine.LowLevel.PlayerLoopSystem[] playerLoopSystemArray = list.ToArray()
		UnityEngine.LowLevel.PlayerLoopSystem[] subSystemList3 = playerLoop.subSystemList
		subSystemList3.loopConditionFunction = playerLoopSystem
		subSystemList3.loopConditionFunction = playerLoopSystem2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	static System.Boolean CheckRegist(UnityEngine.LowLevel.PlayerLoopSystem& playerLoop)
		MagicaCloth.MagicaPhysicsManager/<>c__DisplayClass64_0 enumeratorInstance = new MagicaCloth.MagicaPhysicsManager/<>c__DisplayClass64_0()

		enumeratorInstance..ctor()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MagicaPhysicsManager' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		enumeratorInstance.t = typeFromHandle
		UnityEngine.LowLevel.PlayerLoopSystem[] subSystemList = playerLoop.subSystemList

		if (subSystemList != 0)
		    ulong local6 = 0
		    System.Int32 length = subSystemList.Length

		    if (local6 < length)
		        System.Int32 0 = 0
		        UnityEngine.LowLevel.PlayerLoopSystem playerLoopSystem = subSystemList[]

		        if (local6 != 0)
		            UnityEngine.LowLevel.PlayerLoopSystem playerLoopSystem2 = subSystemList[]
		            System.Func`2<UnityEngine.LowLevel.PlayerLoopSystem,System.Boolean> <>9__0 = enumeratorInstance.<>9__0

		            if (<>9__0 == 0)
		                System.Func`2<UnityEngine.LowLevel.PlayerLoopSystem,System.Boolean> func = new System.Func`2<UnityEngine.LowLevel.PlayerLoopSystem,System.Boolean>()

		                func..ctor(enumeratorInstance, {'<CheckRegist>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                enumeratorInstance.<>9__0 = func
		            endif
                    

		            System.Boolean boolean = System.Linq.Enumerable.Any<UnityEngine.LowLevel.PlayerLoopSystem>()

		            if (boolean != False)
                        goto INSN_183D3B5E8
                    endif
		        endif
                
		        local6 += 1

		        INSN_183D3B5E8:
		        return True
		    endif
            
		endif
        
		ulong local14 = 0
		return local14
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPhysicsManager
	System.Void .ctor()
		MagicaCloth.UpdateTimeManager updateTimeManager = new MagicaCloth.UpdateTimeManager()

		updateTimeManager..ctor()
		this.updateTime = updateTimeManager
		MagicaCloth.PhysicsManagerParticleData physicsManagerParticleData = new MagicaCloth.PhysicsManagerParticleData()

		physicsManagerParticleData..ctor()
		this.particle = physicsManagerParticleData
		MagicaCloth.PhysicsManagerBoneData physicsManagerBoneData = new MagicaCloth.PhysicsManagerBoneData()

		physicsManagerBoneData..ctor()
		this.bone = physicsManagerBoneData
		MagicaCloth.PhysicsManagerMeshData physicsManagerMeshData = new MagicaCloth.PhysicsManagerMeshData()

		physicsManagerMeshData..ctor()
		this.mesh = physicsManagerMeshData
		MagicaCloth.PhysicsManagerTeamData physicsManagerTeamData = new MagicaCloth.PhysicsManagerTeamData()

		physicsManagerTeamData..ctor()
		this.team = physicsManagerTeamData
		MagicaCloth.PhysicsManagerWindData physicsManagerWindData = new MagicaCloth.PhysicsManagerWindData()

		physicsManagerWindData..ctor()
		this.wind = physicsManagerWindData
		MagicaCloth.PhysicsManagerComponent physicsManagerComponent = new MagicaCloth.PhysicsManagerComponent()

		physicsManagerComponent..ctor()
		this.component = physicsManagerComponent
		MagicaCloth.PhysicsManagerCompute physicsManagerCompute = new MagicaCloth.PhysicsManagerCompute()

		physicsManagerCompute..ctor()
		this.compute = physicsManagerCompute
		MagicaCloth.PhysicsManagerPreUpdateEvent physicsManagerPreUpdateEvent = new MagicaCloth.PhysicsManagerPreUpdateEvent()

		physicsManagerPreUpdateEvent..ctor()
		this.OnPreUpdate = physicsManagerPreUpdateEvent
		MagicaCloth.PhysicsManagerPostUpdateEvent physicsManagerPostUpdateEvent = new MagicaCloth.PhysicsManagerPostUpdateEvent()

		physicsManagerPostUpdateEvent..ctor()
		this.OnPostUpdate = physicsManagerPostUpdateEvent
		this.isActive = True

		base..ctor()
		return


