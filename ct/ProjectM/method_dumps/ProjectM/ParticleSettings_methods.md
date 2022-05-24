Type: ParticleSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.ParticleSettings
	System.Void Awake()

		UnityEngine.Transform transform = base.transform
		this.Transform = transform



	Generated Pseudocode:

	Declaring Type: ProjectM.ParticleSettings
	System.Boolean EnsureChildrenExist()
		System.Collections.Generic.List`1<UnityEngine.ParticleSystem> _ParticleSystemsInChildren = ProjectM.ParticleSettings._ParticleSystemsInChildren

		_ParticleSystemsInChildren.Clear()
		System.Collections.Generic.List`1<UnityEngine.ParticleSystem> _ParticleSystemsInChildren2 = ProjectM.ParticleSettings._ParticleSystemsInChildren

		base.GetComponentsInChildren<UnityEngine.ParticleSystem>(_ParticleSystemsInChildren2) //(List`1 results)
		System.Collections.Generic.List`1<UnityEngine.ParticleSystem> _ParticleSystemsInChildren3 = ProjectM.ParticleSettings._ParticleSystemsInChildren
		ProjectM.ParticleSettings/ParticleSetting[] particleSystems = this.ParticleSystems
		System.Int32 length = particleSystems.Length

		if ( != length)
		    System.Collections.Generic.List`1<UnityEngine.ParticleSystem> _ParticleSystemsInChildren4 = ProjectM.ParticleSettings._ParticleSystemsInChildren

		    this.CreateParticleSettings(_ParticleSystemsInChildren4) //(List`1 particleSystems)
		endif
        
		ulong local10 = 0
		System.Collections.Generic.List`1<UnityEngine.ParticleSystem> _ParticleSystemsInChildren5 = ProjectM.ParticleSettings._ParticleSystemsInChildren

		if (local10 < )
		    System.Collections.Generic.List`1<UnityEngine.ParticleSystem> _ParticleSystemsInChildren6 = ProjectM.ParticleSettings._ParticleSystemsInChildren
		    ProjectM.ParticleSettings/ParticleSetting[] particleSystems2 = this.ParticleSystems
		    local10 += 2
		    local10 += local10

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean != False)
		        System.Collections.Generic.List`1<UnityEngine.ParticleSystem> _ParticleSystemsInChildren7 = ProjectM.ParticleSettings._ParticleSystemsInChildren

		        this.CreateParticleSettings(_ParticleSystemsInChildren7) //(List`1 particleSystems)
		    endif
            
		    local10 += 1
		endwhile
        
		goto INSN_182AC9D42
        
		System.Collections.Generic.List`1<UnityEngine.Rendering.HighDefinition.DecalProjector> _DecalProjectorInChildren = ProjectM.ParticleSettings._DecalProjectorInChildren

		_DecalProjectorInChildren.Clear()
		System.Collections.Generic.List`1<UnityEngine.Rendering.HighDefinition.DecalProjector> _DecalProjectorInChildren2 = ProjectM.ParticleSettings._DecalProjectorInChildren

		base.GetComponentsInChildren<UnityEngine.Rendering.HighDefinition.DecalProjector>(_DecalProjectorInChildren2) //(List`1 results)
		System.Collections.Generic.List`1<UnityEngine.Rendering.HighDefinition.DecalProjector> _DecalProjectorInChildren3 = ProjectM.ParticleSettings._DecalProjectorInChildren
		ProjectM.ParticleSettings/DecalSetting[] decalProjectors = this.DecalProjectors
		System.Int32 length2 = decalProjectors.Length

		if ( == length2)
            goto INSN_182AC9F0A
        endif
		System.Collections.Generic.List`1<UnityEngine.Rendering.HighDefinition.DecalProjector> _DecalProjectorInChildren4 = ProjectM.ParticleSettings._DecalProjectorInChildren

		this.CreateDecalSettings(_DecalProjectorInChildren4) //(List`1 decalProjectors)

		INSN_182AC9F0A:
		System.Collections.Generic.List`1<UnityEngine.Rendering.HighDefinition.DecalProjector> _DecalProjectorInChildren5 = ProjectM.ParticleSettings._DecalProjectorInChildren

		if (local10 < )
		    System.Collections.Generic.List`1<UnityEngine.Rendering.HighDefinition.DecalProjector> _DecalProjectorInChildren6 = ProjectM.ParticleSettings._DecalProjectorInChildren
		    ProjectM.ParticleSettings/DecalSetting[] decalProjectors2 = this.DecalProjectors
		    local10 += 1
		    ProjectM.ParticleSettings/DecalSetting local30 = decalProjectors2[local10]

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		    if (boolean2 != False)
		        System.Collections.Generic.List`1<UnityEngine.Rendering.HighDefinition.DecalProjector> _DecalProjectorInChildren7 = ProjectM.ParticleSettings._DecalProjectorInChildren

		        this.CreateDecalSettings(_DecalProjectorInChildren7) //(List`1 decalProjectors)
		    endif
            
		    local10 += 1
		endwhile
        
		goto INSN_182AC9F2D
        
		System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect> _VisualEffectInChildren = ProjectM.ParticleSettings._VisualEffectInChildren

		_VisualEffectInChildren.Clear()
		System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect> _VisualEffectInChildren2 = ProjectM.ParticleSettings._VisualEffectInChildren

		base.GetComponentsInChildren<UnityEngine.VFX.VisualEffect>(_VisualEffectInChildren2) //(List`1 results)
		System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect> _VisualEffectInChildren3 = ProjectM.ParticleSettings._VisualEffectInChildren
		ProjectM.ParticleSettings/VisualEffectSetting[] visualEffects = this.VisualEffects
		System.Int32 length3 = visualEffects.Length

		if ( != length3)
            goto INSN_182ACA1E5
        endif
		System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect> _VisualEffectInChildren4 = ProjectM.ParticleSettings._VisualEffectInChildren

		if (local10 >= )
            goto INSN_182ACA21E
        endif
		System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect> _VisualEffectInChildren5 = ProjectM.ParticleSettings._VisualEffectInChildren
		ProjectM.ParticleSettings/VisualEffectSetting[] visualEffects2 = this.VisualEffects
		System.Int32 0 = 0
		ProjectM.ParticleSettings/VisualEffectSetting visualEffectSetting = visualEffects2[]

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		if (boolean3 != False)
		    System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect> _VisualEffectInChildren6 = ProjectM.ParticleSettings._VisualEffectInChildren

		    this.CreateVisualEffectSettings(_VisualEffectInChildren6) //(List`1 visualEffects)
		endif
        
		local10 += 1
		endwhile
    
		goto INSN_182ACA0E1
    
		System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect> _VisualEffectInChildren7 = ProjectM.ParticleSettings._VisualEffectInChildren

		this.CreateVisualEffectSettings(_VisualEffectInChildren7) //(List`1 visualEffects)
		System.Int64 local52 = 1

		INSN_182ACA21E:
		return local52
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ParticleSettings
	System.Void CreateParticleSettings(System.Collections.Generic.List`1<UnityEngine.ParticleSystem> particleSystems)
		ulong local2 = 0
		System.Int32 _size = particleSystems._size
		ProjectM.ParticleSettings/ParticleSetting[] local4 = new ProjectM.ParticleSettings/ParticleSetting[_size]
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 32
		System.Int32 _size2 = particleSystems._size

		if (local6 < _size2)
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = particleSystems._items
		    ulong local11 = 0
		    ulong local12 = 0
		     local13 = _items[local7]
		    ProjectM.ParticleSettings/ParticleSetting[] particleSystems = this.ParticleSystems
		    System.Int32 length = particleSystems.Length

		    if (local12 < length)
		        System.Int32 2 = 2
		         += 2

		        System.Boolean boolean = UnityEngine.Object.op_Equality()

		        if (boolean == False)
		            local12 += 1
		        endif
                
		        ProjectM.ParticleSettings/ParticleSetting[] particleSystems2 = this.ParticleSystems
		        local12 += local12
		    endif
            
		    local5 += 2
		    local5 += local4
		    local5.m_value = local13
		    local5 += 1
		    local7 += 8
		endif
        
		this.ParticleSystems = local4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ParticleSettings
	System.Void CreateDecalSettings(System.Collections.Generic.List`1<UnityEngine.Rendering.HighDefinition.DecalProjector> decalProjectors)
		ulong local2 = 0
		System.Int32 _size = decalProjectors._size
		ProjectM.ParticleSettings/DecalSetting[] local4 = new ProjectM.ParticleSettings/DecalSetting[_size]
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 32
		System.Int32 _size2 = decalProjectors._size

		if (local6 < _size2)
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = decalProjectors._items
		    ulong local11 = 0
		     local12 = _items[local7]
		    ProjectM.ParticleSettings/DecalSetting[] decalProjectors = this.DecalProjectors
		    System.Int32 length = decalProjectors.Length

		    if (local11 < length)
		        System.Int32 1 = 1
		        ProjectM.ParticleSettings/DecalSetting local15 = decalProjectors[]

		        System.Boolean boolean = UnityEngine.Object.op_Equality()

		        if (boolean == False)
		            local11 += 1
		        endif
                
		        ProjectM.ParticleSettings/DecalSetting[] decalProjectors2 = this.DecalProjectors
		        ProjectM.ParticleSettings/DecalSetting local19 = decalProjectors2[local11]
		    endif
            
		    local5 += 1
		    local5 += local4
		    local5.m_value = local12
		    local5. = local23
		    local5 += 1
		    local7 += 8
		endif
        
		this.DecalProjectors = local4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ParticleSettings
	System.Void CreateVisualEffectSettings(System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect> visualEffects)
		ulong local2 = 0
		System.Int32 _size = visualEffects._size
		ProjectM.ParticleSettings/VisualEffectSetting[] local4 = new ProjectM.ParticleSettings/VisualEffectSetting[_size]
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 32 = 32
		System.Int32 _size2 = visualEffects._size

		if (local6 < _size2)
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = visualEffects._items
		    ulong local10 = 0
		     local11 = _items[]
		    ProjectM.ParticleSettings/VisualEffectSetting[] visualEffects = this.VisualEffects
		    System.Int32 length = visualEffects.Length

		    if (local10 < length)
		        System.Int32 0 = 0
		        ProjectM.ParticleSettings/VisualEffectSetting visualEffectSetting = visualEffects[]

		        System.Boolean boolean = UnityEngine.Object.op_Equality()

		        if (boolean == False)
		            local10 += 1
		        endif
                
		        System.Int32 2 = 2
		        System.Int32 0 = 0
		        local5 += 1
		         += 8
		    endif
            
		    this.VisualEffects = local4
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ParticleSettings
	System.Void OnDrawGizmosSelected()

		if (this.UseCullingSphere != False)
		    ulong local1 = 0

		    ..ctor(0.28999999165534973, 0.6499999761581421, 1) //(Single r, Single g, Single b)

		    UnityEngine.Gizmos.color = local1

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z

		    UnityEngine.Gizmos.DrawWireSphere()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ParticleSettings
	System.Void .ctor()
		this.ParticleSystems = Empty
		this.DecalProjectors = Empty
		this.VisualEffects = Empty
		this.BoundingSphere = 1
		this.CullingDuration = 1

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ParticleSettings
	static System.Void .cctor()
		System.Collections.Generic.List`1<UnityEngine.ParticleSystem> list = new System.Collections.Generic.List`1<UnityEngine.ParticleSystem>()

		list..ctor()
		ProjectM.ParticleSettings._ParticleSystemsInChildren = list
		System.Collections.Generic.List`1<UnityEngine.Rendering.HighDefinition.DecalProjector> list2 = new System.Collections.Generic.List`1<UnityEngine.Rendering.HighDefinition.DecalProjector>()

		list2..ctor()
		 += 8
		ProjectM.ParticleSettings._ParticleSystemsInChildren = list2
		System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect> list3 = new System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect>()

		list3..ctor()
		 += 16
		ProjectM.ParticleSettings._ParticleSystemsInChildren = list3


