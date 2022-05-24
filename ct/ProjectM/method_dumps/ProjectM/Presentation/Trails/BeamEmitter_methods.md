Type: BeamEmitter


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.BeamEmitter
	System.Void Awake()
		ProjectM.Presentation.Trails.TrailSystemManager Instance = ProjectM.Presentation.Trails.TrailSystemManager.<Instance>k__BackingField
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(Instance, local3) //(Object x, Object y)

		if (boolean != False)
		    ulong local5 = 0

		    ProjectM.Presentation.Trails.TrailSystemManager.Initialize()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.BeamEmitter
	System.Void LateUpdate()

		if (this._IsPlaying != False)
		    ProjectM.Presentation.Trails.TrailSystemID _ParticleSystemID = this._ParticleSystemID
		    ProjectM.Presentation.Trails.TrailSystemID none = ProjectM.Presentation.Trails.TrailSystemID.None

		    System.Boolean boolean = ProjectM.Presentation.Trails.TrailSystemID.op_Equality(_ParticleSystemID, none) //(TrailSystemID a, TrailSystemID b)
		    ulong local5 = 0

		    if (boolean != False)
		        UnityEngine.Color startColor = this.StartColor

		        UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit(startColor) //(Color c)
		        System.Single width = this.Width
		        UnityEngine.Gradient colorOverLifetime = this.ColorOverLifetime
		        UnityEngine.AnimationCurve sizeOverLifetime = this.SizeOverLifetime

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		        UnityEngine.GameObject gameObject = base.gameObject
		        ulong local30 = 0

		        System.Int32 layer = gameObject.layer

		        ProjectM.Presentation.Trails.TrailSystemID trailSystemID = boolean.RequestTrailSystem(local30, 0x7D0) //(EmitterData emitterData, Int32 maxParticleCount)
		        this._ParticleSystemID = trailSystemID
		    endif
            
		    ProjectM.Presentation.Trails.TrailSystemID _ParticleSystemID2 = this._ParticleSystemID
		    ProjectM.Presentation.Trails.TrailSystemID none2 = ProjectM.Presentation.Trails.TrailSystemID.None

		    System.Boolean boolean2 = ProjectM.Presentation.Trails.TrailSystemID.op_Equality(_ParticleSystemID2, none2) //(TrailSystemID a, TrailSystemID b)

		    if (boolean2 != False)
                goto INSN_181DDA4BB
            endif
		    System.Single single = this.StartPos.z

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Vector3 up = .up
		    ulong local47 = 0

		    System.Single time = UnityEngine.Time.time
		    System.Single minMoveDistance = this.MinMoveDistance

		    this.UpdateBeam()

		    INSN_181DDA4BB:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.BeamEmitter
	System.Void UpdateBeam(UnityEngine.Vector3 startPos, UnityEngine.Vector3 endPos, UnityEngine.Vector3 upVector, System.Single startTime, System.Single minMoveDistance)
		ulong local6 = 0
		System.Single single = endPos.z
		System.Single single2 = startPos.z

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)
		    System.Single single3 = endPos.z
		    System.Single single4 = startPos.z

		    System.Single single5 = UnityEngine.Vector3.Distance()
		    System.Single single6 = startPos.z
		    System.Single single7 = endPos.z
		    ulong local17 = 0

		    UnityEngine.Vector3 normalized = .normalized
		    System.Single single8 = upVector.z
		    System.Single single9 = normalized.z

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()
		    ProjectM.Presentation.Trails.TrailSystemManager Instance = ProjectM.Presentation.Trails.TrailSystemManager.<Instance>k__BackingField
		    ProjectM.Presentation.Trails.TrailSystemID _ParticleSystemID = this._ParticleSystemID

		    ProjectM.Presentation.Trails.StunParticleSystem particleSystem = Instance.GetParticleSystem(_ParticleSystemID) //(TrailSystemID id)

		    particleSystem.ClearParticleSystem()

		    while (1 == 0)
		        single7 = single5

		        System.Single single10 = UnityEngine.Mathf.Clamp01(single7) //(Single value)

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		        UnityEngine.AnimationCurve xCurve = this.XCurve
		        System.Single single11 = zero.z

		        System.Single single12 = xCurve.Evaluate(single10) //(Single time)
		        UnityEngine.AnimationCurve yCurve = this.YCurve

		        System.Single single13 = yCurve.Evaluate(single10) //(Single time)
		        UnityEngine.AnimationCurve zCurve = this.ZCurve

		        System.Single single14 = zCurve.Evaluate(single10) //(Single time)
		        single10 = single14

		        UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		        System.Single single15 = forward.z
		        single15 = single10

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single16 = startPos.z
		        System.Single single17 = vector3.z
		        single15 = single10

		        UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		        System.Single single18 = zero2.z

		        particleSystem.EmitParticle()

		        if (1 != 0)
		        endwhile
                
		        goto INSN_181DDA971
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.BeamEmitter
	ProjectM.Presentation.Trails.EmitterData GetEmitterData()

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		UnityEngine.GameObject gameObject = il2cppMethodInfo.gameObject

		System.Int32 layer = gameObject.layer
		ulong local16 = 0
		this. = constant3
		this.m_CachedPtr = 
		this._IsPlaying = constant3
		this.EndPos = 
		this.MinMoveDistance = constant3
		this.YCurve = 
		this.StartColor = constant3
		this.Lifetime = local16
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.BeamEmitter
	System.Void Play()
		this._IsPlaying = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.BeamEmitter
	System.Void Stop(System.Boolean clearParticles)
		this._IsPlaying = False
		ProjectM.Presentation.Trails.TrailSystemManager Instance = ProjectM.Presentation.Trails.TrailSystemManager.<Instance>k__BackingField
		ProjectM.Presentation.Trails.TrailSystemID _ParticleSystemID = this._ParticleSystemID

		Instance.ReturnParticleSystem(_ParticleSystemID, clearParticles) //(TrailSystemID id, Boolean clearParticles)
		ProjectM.Presentation.Trails.TrailSystemID none = ProjectM.Presentation.Trails.TrailSystemID.None
		this._ParticleSystemID = none
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.BeamEmitter
	System.Boolean IsPlaying()
		System.Boolean _IsPlaying = this._IsPlaying
		return _IsPlaying



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.BeamEmitter
	System.Boolean IsAlive()
		ProjectM.Presentation.Trails.TrailSystemID _ParticleSystemID = this._ParticleSystemID
		ProjectM.Presentation.Trails.TrailSystemID none = ProjectM.Presentation.Trails.TrailSystemID.None

		System.Boolean boolean = ProjectM.Presentation.Trails.TrailSystemID.op_Inequality(_ParticleSystemID, none) //(TrailSystemID a, TrailSystemID b)

		if (boolean == False)
		    return boolean
		endif
        
		ProjectM.Presentation.Trails.TrailSystemManager Instance = ProjectM.Presentation.Trails.TrailSystemManager.<Instance>k__BackingField

		System.Int32 freeParticleSystemsCount = Instance.FreeParticleSystemsCount
		System.Boolean local9 = freeParticleSystemsCount > 0
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.BeamEmitter
	System.Void OnDrawGizmos()

		UnityEngine.Color yellow = UnityEngine.Color.yellow

		UnityEngine.Gizmos.set_color()
		System.Single single = this.StartPos.z

		UnityEngine.Gizmos.DrawWireSphere()

		UnityEngine.Color red = UnityEngine.Color.red

		UnityEngine.Gizmos.set_color()
		System.Single single2 = this.EndPos.z

		UnityEngine.Gizmos.DrawWireSphere()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.BeamEmitter
	System.Void .ctor()
		ulong local1 = 0
		ulong local2 = 0
		this.Interpolate = True
		ulong local3 = 0
		this.MinMoveDistance = 0.2
		ulong local4 = 0

		UnityEngine.AnimationCurve animationCurve = UnityEngine.AnimationCurve.Linear(local4, local3, 1, local2) //(Single timeStart, Single valueStart, Single timeEnd, Single valueEnd)
		this.XCurve = animationCurve
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0

		UnityEngine.AnimationCurve animationCurve2 = UnityEngine.AnimationCurve.Linear(local8, local7, 1, local6) //(Single timeStart, Single valueStart, Single timeEnd, Single valueEnd)
		this.YCurve = animationCurve2
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0

		UnityEngine.AnimationCurve animationCurve3 = UnityEngine.AnimationCurve.Linear(local12, local11, 1, local10) //(Single timeStart, Single valueStart, Single timeEnd, Single valueEnd)
		this.ZCurve = animationCurve3

		UnityEngine.Color white = UnityEngine.Color.white
		ulong local16 = 0
		this.Lifetime = 1
		this.Width = 1
		this.StartColor = constant6
		this.Type = 2
		this.UVModeX = 2

		UnityEngine.AnimationCurve animationCurve4 = UnityEngine.AnimationCurve.Linear(local16, 1, 1, 1) //(Single timeStart, Single valueStart, Single timeEnd, Single valueEnd)
		this.SizeOverLifetime = animationCurve4
		this.TilesU = 1
		this.TilesV = 1

		base..ctor()
		return


