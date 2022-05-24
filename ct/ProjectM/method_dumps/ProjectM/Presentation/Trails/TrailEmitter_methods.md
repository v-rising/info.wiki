Type: TrailEmitter


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailEmitter
	static System.Single CubicInterpolate(System.Single y0, System.Single y1, System.Single y2, System.Single y3, System.Single mu)
		return y0



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailEmitter
	System.Void Awake()

		UnityEngine.Transform transform = base.transform
		this._Transform = transform
		ProjectM.Presentation.Trails.TrailSystemManager Instance = ProjectM.Presentation.Trails.TrailSystemManager.<Instance>k__BackingField
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(Instance, local5) //(Object x, Object y)

		if (boolean != False)
		    ulong local7 = 0

		    ProjectM.Presentation.Trails.TrailSystemManager.Initialize()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailEmitter
	System.Void OnDisable()
		ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID = this._TrailSystemID
		ProjectM.Presentation.Trails.TrailSystemID none = ProjectM.Presentation.Trails.TrailSystemID.None

		System.Boolean boolean = ProjectM.Presentation.Trails.TrailSystemID.op_Inequality(_TrailSystemID, none) //(TrailSystemID a, TrailSystemID b)

		if (boolean != False)
		    ProjectM.Presentation.Trails.TrailSystemManager Instance = ProjectM.Presentation.Trails.TrailSystemManager.<Instance>k__BackingField
		    ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID2 = this._TrailSystemID

		    Instance.ReturnParticleSystem(_TrailSystemID2, True) //(TrailSystemID id, Boolean clearParticles)
		    ProjectM.Presentation.Trails.TrailSystemID none2 = ProjectM.Presentation.Trails.TrailSystemID.None
		    this._TrailSystemID = none2
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailEmitter
	System.Void Update()
		ulong local1 = 0

		if (this._IsPlaying != local1)
		    ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID = this._TrailSystemID
		    ProjectM.Presentation.Trails.TrailSystemID none = ProjectM.Presentation.Trails.TrailSystemID.None

		    System.Boolean boolean = ProjectM.Presentation.Trails.TrailSystemID.op_Equality(_TrailSystemID, none) //(TrailSystemID a, TrailSystemID b)

		    if (boolean != False)
                goto INSN_182C3B5FF
            endif
		    UnityEngine.Transform _Transform = this._Transform
		    ulong local7 = 0

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z
		    System.Single single2 = this._LastEmittedPosition.z
		    System.Single single3 = position.z

		    System.Single single4 = UnityEngine.Vector3.Distance()

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    System.Single sqrMagnitude = .sqrMagnitude
		    System.Single minMoveDistance = this.MinMoveDistance

		    if (local7 != 0)
		        System.Boolean interpolate = this.Interpolate

		        if (interpolate == False)

		            if (this.InterpolateRotation != local7)
		            endif
                    

		            if (interpolate != False)
                        goto INSN_182C3B18B
                    endif
		        endif
                

		        UnityEngine.Vector3 normalized = .normalized
		        minMoveDistance = sqrMagnitude
		        sqrMagnitude = single4

		        INSN_182C3B18B:
		        System.Single single5 = this._OldPos.z
		        System.Single single6 = this._OlderPos.z
		        System.Single single7 = this._OldPos.z
		        UnityEngine.Transform _Transform2 = this._Transform

		        UnityEngine.Quaternion rotation = .rotation

		        ..ctor(_Transform2) //(T value)
		        ulong local36 = 0

		        System.Single time = UnityEngine.Time.time
		        ulong local38 = 0
		        single7 = time

		        System.Single deltaTime = UnityEngine.Time.deltaTime
		        single5 = deltaTime

		        T value = local38.Value

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Lerp()

		        if (local7 != 0)
                    goto INSN_182C3B46B
                endif
		        ProjectM.Presentation.Trails.TrailSystemManager Instance = ProjectM.Presentation.Trails.TrailSystemManager.<Instance>k__BackingField
		        ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID2 = this._TrailSystemID

		        ProjectM.Presentation.Trails.StunParticleSystem particleSystem = Instance.GetParticleSystem(_TrailSystemID2) //(TrailSystemID id)

		        INSN_182C3B46B:

		        particleSystem.EmitParticle()
		        local7 += 1
		        this._LastEmittedPosition.z = single6

		        if (local7 > 25)
		        endif
                

		        if (local7 > 0)
		            this._LastEmittedRotation = constant23
		        endif
                
		        System.Single single8 = this._OldPos.z
		        this._OlderPos.z = single8
		        System.Single single9 = this._LastEmittedPosition.z
		        this._OldPos.z = single9
		    endif
            

		    if (this._IsStopping == False)
                goto INSN_182C3B5FF
            endif
		    ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID3 = this._TrailSystemID
		    ProjectM.Presentation.Trails.TrailSystemID none2 = ProjectM.Presentation.Trails.TrailSystemID.None

		    System.Boolean boolean2 = ProjectM.Presentation.Trails.TrailSystemID.op_Inequality(_TrailSystemID3, none2) //(TrailSystemID a, TrailSystemID b)

		    if (boolean2 == False)
                goto INSN_182C3B5FF
            endif
		    ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID4 = this._TrailSystemID

		    ProjectM.Presentation.Trails.StunParticleSystem particleSystem2 = boolean2.GetParticleSystem(_TrailSystemID4) //(TrailSystemID id)

		    System.Int32 particlesAlive = particleSystem2.ParticlesAlive

		    if (particlesAlive != 0)
                goto INSN_182C3B5FF
            endif
		    ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID5 = this._TrailSystemID
		    ulong local63 = 0

		    particlesAlive.ReturnParticleSystem(_TrailSystemID5, local63) //(TrailSystemID id, Boolean clearParticles)
		    ProjectM.Presentation.Trails.TrailSystemID none3 = ProjectM.Presentation.Trails.TrailSystemID.None
		    this._TrailSystemID = none3

		    INSN_182C3B5FF:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailEmitter
	ProjectM.Presentation.Trails.EmitterData GetEmitterData()
		ulong local2 = 0

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()

		UnityEngine.Vector3 position = this.position

		UnityEngine.Quaternion rotation = this.rotation

		UnityEngine.GameObject gameObject = il2cppMethodInfo.gameObject

		System.Int32 layer = gameObject.layer
		this. = constant5
		this.m_CachedPtr = 
		this.Interpolate = constant5
		this.StartColor.b = 
		this.FadeOutTime = constant5
		this.ColorOverLifetime = 
		this.OffsetXOverLifetime = constant5
		this.OffsetZOverLifetime = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailEmitter
	System.Void Play()
		ulong local1 = 0

		System.Boolean enabled = base.enabled

		if (enabled != False)

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		    if (activeInHierarchy != False)
		        ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID = this._TrailSystemID
		        ProjectM.Presentation.Trails.TrailSystemID none = ProjectM.Presentation.Trails.TrailSystemID.None

		        System.Boolean boolean = ProjectM.Presentation.Trails.TrailSystemID.op_Inequality(_TrailSystemID, none) //(TrailSystemID a, TrailSystemID b)

		        if (boolean == False)
		            ulong local12 = 0
		            this._TimeStopped = local12
		            UnityEngine.Transform _Transform = this._Transform

		            UnityEngine.Vector3 position = .position
		            UnityEngine.Transform _Transform2 = this._Transform
		            System.Single single = position.z

		            UnityEngine.Quaternion rotation = .rotation
		            this._IsPlaying = True
		            this._LastEmittedRotation = constant22
		            this._LastEmittedPosition.z = single

		            UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		            System.Single single2 = forward.z
		            this._OlderPos.z = single
		            System.Single single3 = this._LastEmittedPosition.z
		            this._OldPos.z = single3
		            ulong local25 = 0

		            ProjectM.Presentation.Trails.EmitterData emitterData = local25.GetEmitterData()
		            UnityEngine.AnimationCurve sizeOverLifetime = emitterData.SizeOverLifetime
		              = emitterData.

		            ProjectM.Presentation.Trails.TrailSystemID trailSystemID = single3.RequestTrailSystem()
		            ulong local37 = 0
		            this._TrailSystemID = trailSystemID

		            System.Single time = UnityEngine.Time.time
		            ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID2 = this._TrailSystemID

		            ProjectM.Presentation.Trails.StunParticleSystem particleSystem = trailSystemID.GetParticleSystem(_TrailSystemID2) //(TrailSystemID id)

		            particleSystem.EmitParticle()
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailEmitter
	System.Void Stop(System.Boolean clearParticles)
		ulong local2 = 0
		this._IsPlaying = False

		System.Single time = UnityEngine.Time.time

		..ctor(clearParticles) //(T value)
		this._TimeStopped = local4

		if (clearParticles == False)
		    ProjectM.Presentation.Trails.TrailSystemManager Instance = ProjectM.Presentation.Trails.TrailSystemManager.<Instance>k__BackingField

		    ProjectM.Presentation.Trails.EmitterData emitterData = .GetEmitterData()
		    UnityEngine.AnimationCurve sizeOverLifetime = emitterData.SizeOverLifetime
		    UnityEngine.AnimationCurve offsetYOverLifetime = emitterData.OffsetYOverLifetime
		    UnityEngine.Material material = emitterData.Material
		    System.Int16 tilesU = emitterData.TilesU
		    System.Single single = emitterData.Position.z
		    System.Single single2 = emitterData.Rotation.w
		      = emitterData.

		    Instance.SetEmitterData()
		    return
		endif
        
		ProjectM.Presentation.Trails.TrailSystemManager Instance2 = ProjectM.Presentation.Trails.TrailSystemManager.<Instance>k__BackingField
		ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID = this._TrailSystemID

		Instance2.ReturnParticleSystem(_TrailSystemID, True) //(TrailSystemID id, Boolean clearParticles)
		ProjectM.Presentation.Trails.TrailSystemID none = ProjectM.Presentation.Trails.TrailSystemID.None
		this._TrailSystemID = none
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailEmitter
	System.Boolean IsPlaying()
		System.Boolean _IsPlaying = this._IsPlaying
		return _IsPlaying



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailEmitter
	System.Boolean IsAlive()
		ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID = this._TrailSystemID
		ProjectM.Presentation.Trails.TrailSystemID none = ProjectM.Presentation.Trails.TrailSystemID.None

		System.Boolean boolean = ProjectM.Presentation.Trails.TrailSystemID.op_Inequality(_TrailSystemID, none) //(TrailSystemID a, TrailSystemID b)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailEmitter
	System.Int32 ParticlesAlive()
		ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID = this._TrailSystemID
		ProjectM.Presentation.Trails.TrailSystemID none = ProjectM.Presentation.Trails.TrailSystemID.None

		System.Boolean boolean = ProjectM.Presentation.Trails.TrailSystemID.op_Inequality(_TrailSystemID, none) //(TrailSystemID a, TrailSystemID b)

		if (boolean == False)
		    ulong local5 = 0
		    return local5
		endif
        
		ProjectM.Presentation.Trails.TrailSystemManager Instance = ProjectM.Presentation.Trails.TrailSystemManager.<Instance>k__BackingField
		ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID2 = this._TrailSystemID

		ProjectM.Presentation.Trails.StunParticleSystem particleSystem = Instance.GetParticleSystem(_TrailSystemID2) //(TrailSystemID id)

		System.Int32 particlesAlive = particleSystem.ParticlesAlive
		return particlesAlive
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailEmitter
	System.Void OnDrawGizmos()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 position = this.position

		UnityEngine.Gizmos.DrawWireSphere()
		ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID = this._TrailSystemID
		ProjectM.Presentation.Trails.TrailSystemID none = ProjectM.Presentation.Trails.TrailSystemID.None

		System.Boolean boolean = ProjectM.Presentation.Trails.TrailSystemID.op_Inequality(_TrailSystemID, none) //(TrailSystemID a, TrailSystemID b)

		if (boolean != False)
		    ProjectM.Presentation.Trails.TrailSystemManager Instance = ProjectM.Presentation.Trails.TrailSystemManager.<Instance>k__BackingField
		    ProjectM.Presentation.Trails.TrailSystemID _TrailSystemID2 = this._TrailSystemID

		    ProjectM.Presentation.Trails.StunParticleSystem particleSystem = Instance.GetParticleSystem(_TrailSystemID2) //(TrailSystemID id)

		    ProjectM.Presentation.Trails.ParticleArrayData particleArrayData = Instance.GetParticleArrayData()

		    System.Int32 particlesAlive = particleSystem.ParticlesAlive

		    if (particlesAlive > 0)

		        if (particleSystem < )
		            System.Int64 local20 = particleSystem * 52

		            UnityEngine.Color color = UnityEngine.Color32.op_Implicit()

		            UnityEngine.Gizmos.set_color()

		            UnityEngine.Gizmos.DrawWireSphere()
		            particleSystem += 1
		        endwhile
                
		        goto INSN_182C3A760
                
		        ulong local25 = 0

		        if ( <= 0)
                    goto INSN_182C3A6C3
                endif
		        System.Int64 local26 = local25 * 52

		        UnityEngine.Color color2 = UnityEngine.Color32.op_Implicit()

		        UnityEngine.Gizmos.set_color()

		        UnityEngine.Gizmos.DrawWireSphere()
		        local25 += 1
		    endwhile
            
		    goto INSN_182C3A760
            
		    return
		    System.Int64 local31 = constant48 * 52

		    UnityEngine.Color color3 = UnityEngine.Color32.op_Implicit()

		    UnityEngine.Gizmos.set_color()

		    UnityEngine.Gizmos.DrawWireSphere()
		     += 1
		endwhile
        
		goto INSN_182C3A760
        

		INSN_182C3A760:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailEmitter
	System.Void .ctor()
		this.Interpolate = True
		this.MinMoveDistance = 0.2

		UnityEngine.Color white = UnityEngine.Color.white
		ulong local3 = 0
		this.Lifetime = 1
		this.Width = 1
		this.StartColor = constant3
		this.FadeOutTime = 1
		ulong local4 = 0
		this.Type = 1
		this.UVModeX = 1

		UnityEngine.AnimationCurve animationCurve = UnityEngine.AnimationCurve.Linear(local4, 1, 1, 1) //(Single timeStart, Single valueStart, Single timeEnd, Single valueEnd)
		this.SizeOverLifetime = animationCurve
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0

		UnityEngine.AnimationCurve animationCurve2 = UnityEngine.AnimationCurve.Linear(local8, local7, 1, local6) //(Single timeStart, Single valueStart, Single timeEnd, Single valueEnd)
		this.OffsetXOverLifetime = animationCurve2
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0

		UnityEngine.AnimationCurve animationCurve3 = UnityEngine.AnimationCurve.Linear(local12, local11, 1, local10) //(Single timeStart, Single valueStart, Single timeEnd, Single valueEnd)
		this.OffsetYOverLifetime = animationCurve3
		ulong local14 = 0
		ulong local15 = 0
		ulong local16 = 0

		UnityEngine.AnimationCurve animationCurve4 = UnityEngine.AnimationCurve.Linear(local16, local15, 1, local14) //(Single timeStart, Single valueStart, Single timeEnd, Single valueEnd)
		this.OffsetZOverLifetime = animationCurve4
		this.TilesU = 1
		this.TilesV = 1

		base..ctor()
		return


