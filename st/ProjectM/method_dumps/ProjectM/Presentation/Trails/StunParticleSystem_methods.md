Type: StunParticleSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.StunParticleSystem
	System.Int32 get_ParticlesAlive()
		System.Int32 _MinIndex = this._MinIndex
		System.Int32 _MaxIndex = this._MaxIndex

		if (_MinIndex != _MaxIndex)
		    System.Int32 _MaxParticles = this._MaxParticles
		    _MaxParticles -= _MinIndex
		    _MaxParticles += _MaxIndex
		    return _MaxParticles
		    _MaxIndex -= _MinIndex
		    _MaxParticles = _MaxIndex
		    return _MaxParticles
		endif
        
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.StunParticleSystem
	System.Int32 get_MaxParticleCount()
		System.Int32 _MaxParticles = this._MaxParticles
		return _MaxParticles



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.StunParticleSystem
	System.Void .ctor(System.Int32 maxParticleCount)

		base..ctor()
		ProjectM.Presentation.Trails.Particle[] local3 = new ProjectM.Presentation.Trails.Particle[maxParticleCount]
		this._Particles = local3
		UnityEngine.Color32[] local4 = new UnityEngine.Color32[maxParticleCount]
		this._Color = local4
		ProjectM.Presentation.Trails.ParticlePositionData[] local5 = new ProjectM.Presentation.Trails.ParticlePositionData[maxParticleCount]
		this._PositionData = local5
		this._MaxParticles = maxParticleCount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.StunParticleSystem
	System.Void ClearParticleSystem()
		ulong local1 = 0
		this._MinIndex = local1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.StunParticleSystem
	System.Void EmitParticle(ProjectM.Presentation.Trails.ParticleCreationData& particle)
		ulong local4 = 0
		System.Int32 _MaxIndex = this._MaxIndex
		System.Int32 local6 = _MaxIndex + 1
		System.Int32 _MinIndex = this._MinIndex

		if (_MaxIndex != _MinIndex)

		    if (local6 != _MinIndex)
		    endif
            
		    UnityEngine.Quaternion rotation = particle.Rotation

		    [instruction error - managed method being called is null]
		    ProjectM.Presentation.Trails.Particle[] _Particles = this._Particles
		    _MinIndex = local6
		    System.Int64 local15 = _MinIndex * 52
		    local15. = rotation
		    local15. = constant5
		    local15. = rotation
		    local15. = _MinIndex
		    this._MaxIndex = local6
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.StunParticleSystem
	System.Void EmitParticle(ProjectM.Presentation.Trails.ParticleCreationData& particle, UnityEngine.Vector3 localOffset)
		ulong local5 = 0
		System.Int32 _MaxIndex = this._MaxIndex
		System.Int32 local7 = _MaxIndex + 1
		System.Int32 _MinIndex = this._MinIndex

		if (_MaxIndex != _MinIndex)

		    if (local7 != _MinIndex)
		    endif
            
		    UnityEngine.Quaternion rotation = particle.Rotation

		    [instruction error - managed method being called is null]
		    ProjectM.Presentation.Trails.Particle[] _Particles = this._Particles
		    System.Int64 local16 = local7 * 52
		    local16. = rotation
		    local16. = constant4
		    local16. = rotation
		    local16. = local7
		    this._MaxIndex = local7
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.StunParticleSystem
	ProjectM.Presentation.Trails.ParticleArrayData GetParticleArrayData()

		if (constant4 != constant2)
		     -= constant4
		     += constant2
		     -= constant4
		else
		    ulong local7 = 0
		endif
        
		this. = il2cppMethodInfo
		this._Particles = local4
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.StunParticleSystem
	System.Boolean UpdateParticleSystem(System.Single time, ProjectM.Presentation.Trails.EmitterData& emitterData)
		System.Int32 _MinIndex = this._MinIndex
		System.Int32 _MaxIndex = this._MaxIndex
		ulong local6 = 0

		if (_MinIndex != _MaxIndex)
		    ProjectM.Presentation.Trails.Particle[] _Particles = this._Particles
		    System.Int64 local8 = _MinIndex * 52
		    ProjectM.Presentation.Trails.Particle local9 = _Particles[local8]

		    if (time > local9)
		        System.Int32 local10 = _MinIndex + 1

		        if (local10 != _MaxIndex)
		        else
		            this._MaxIndex = local6
		        endif
                
		        this._MinIndex = local6
		        System.Int32 _MaxIndex2 = this._MaxIndex

		        if (local6 == _MaxIndex2)
		        endif
                

		        if (emitterData.UpdateParticles == local6)
                    goto INSN_184BB5510
                endif

		        if (this._MinIndex == _MaxIndex)
                    goto INSN_184BB5510
                endif

		        if ( == local6)
                    goto INSN_184BB5182
                endif
		        System.Single fadeOutTime = emitterData.FadeOutTime
		        ulong local13 = 0

		        INSN_184BB5182:

		        UnityEngine.Color white = UnityEngine.Color.white

		        UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		        System.Int32 local19 = color32.rgba

		        if (local6 == 0)
                    goto INSN_184BB521D
                endif

		        System.Single value = .Value
		        fadeOutTime = time
		        value = fadeOutTime

		        System.Single single = UnityEngine.Mathf.Clamp01(value) //(Single value)
		        ulong local23 = 0

		        [instruction error - managed method being called is null]

		        UnityEngine.Color32 color322 = UnityEngine.Color32.op_Implicit(local23) //(Color c)
		        System.Int32 local27 = color322.rgba

		        INSN_184BB521D:

		        if (emitterData.OffsetXOverLifetime == local6)
                    goto INSN_184BB5239
                endif

		        if (emitterData.OffsetYOverLifetime == local6)
                    goto INSN_184BB5239
                endif

		        INSN_184BB5239:
		        ProjectM.Presentation.Trails.Particle[] _Particles2 = this._Particles
		        System.Int32 _MinIndex2 = this._MinIndex
		        System.Int32 length = _Particles2.Length
		        System.Int32 _MaxIndex3 = this._MaxIndex

		        if (_MinIndex2 == _MaxIndex3)
                    goto INSN_184BB5273
                endif
		        System.Int32 _MaxParticles = this._MaxParticles
		        _MaxParticles -= _MinIndex2
		        _MaxParticles += _MaxIndex3
		        _MaxParticles = _MaxIndex3
		        _MaxParticles -= _MinIndex2

		        INSN_184BB5273:

		        if (local6 <= 0)
                    goto INSN_184BB5510
                endif
		        ProjectM.Presentation.Trails.Particle[] _Particles3 = this._Particles
		        System.Int64 local35 = _MinIndex2 * 52
		        UnityEngine.AnimationCurve sizeOverLifetime = emitterData.SizeOverLifetime

		        System.Single single2 = sizeOverLifetime.Evaluate(time) //(Single time)
		        ProjectM.Presentation.Trails.Particle[] _Particles4 = this._Particles
		        ProjectM.Presentation.Trails.Particle local40 = _Particles4[local35]
		        ProjectM.Presentation.Trails.Particle local41 = _Particles4[local35]

		        if ( == local6)
                    goto INSN_184BB53FC
                endif
		        UnityEngine.AnimationCurve offsetXOverLifetime = emitterData.OffsetXOverLifetime

		        System.Single single3 = offsetXOverLifetime.Evaluate(time) //(Single time)
		        UnityEngine.AnimationCurve offsetYOverLifetime = emitterData.OffsetYOverLifetime

		        System.Single single4 = offsetYOverLifetime.Evaluate(time) //(Single time)
		        UnityEngine.AnimationCurve offsetZOverLifetime = emitterData.OffsetZOverLifetime
		        local34 = single4

		        System.Single single5 = offsetZOverLifetime.Evaluate(time) //(Single time)
		        time = single3

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single6 = vector3.z
		        single5 = time

		        INSN_184BB53FC:
		        UnityEngine.Color32[] _Color = this._Color

		        UnityEngine.Color color = UnityEngine.Color32.op_Implicit(local23) //(Color32 c)
		        UnityEngine.Gradient colorOverLifetime = emitterData.ColorOverLifetime

		        UnityEngine.Color color2 = .Evaluate(time) //(Single time)

		        [instruction error - managed method being called is null]

		        UnityEngine.Color color3 = UnityEngine.Color32.op_Implicit(local23) //(Color32 c)

		        [instruction error - managed method being called is null]

		        UnityEngine.Color32 color323 = UnityEngine.Color32.op_Implicit()
		        _Color[0] = color323
		        ProjectM.Presentation.Trails.ParticlePositionData[] _PositionData = this._PositionData
		        System.Int32 local72 = _MinIndex2 + 1
		        local6 += 1
		        local72.m_value = constant41
		        local72. = local40
		        System.Int32 _MaxIndex4 = this._MaxIndex

		        INSN_184BB5510:
		        System.Int32 _MinIndex3 = this._MinIndex

		        if (_MinIndex3 == _MaxIndex4)
                    goto INSN_184BB552B
                endif
		        System.Int32 _MaxParticles2 = this._MaxParticles
		        _MaxParticles2 -= _MinIndex3
		        _MaxParticles2 += _MaxIndex4
		        _MaxParticles2 = _MaxIndex4
		        _MaxParticles2 -= _MinIndex3

		        INSN_184BB552B:
		        System.Boolean local76 = _MaxParticles2 > 0
		        return local76
		        throw new System.IndexOutOfRangeException()


