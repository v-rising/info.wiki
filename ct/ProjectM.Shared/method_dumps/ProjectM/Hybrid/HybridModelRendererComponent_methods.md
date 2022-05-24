Type: HybridModelRendererComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Int32 get_RendererChangeVersion()
		System.Int32 RendererChangeVersion = this.<RendererChangeVersion>k__BackingField
		return RendererChangeVersion



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void set_RendererChangeVersion(System.Int32 value)
		this.<RendererChangeVersion>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void Awake()
		ulong local1 = 0
		ulong local2 = 0
		UnityEngine.MaterialPropertyBlock materialPropertyBlock = new UnityEngine.MaterialPropertyBlock()

		materialPropertyBlock..ctor()
		 += 8
		ProjectM.Hybrid.HybridModelRendererComponent._RendererAndTag = materialPropertyBlock
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag> _RendererAndTag = ProjectM.Hybrid.HybridModelRendererComponent._RendererAndTag

		_RendererAndTag.Clear()
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag> _RendererAndTag2 = ProjectM.Hybrid.HybridModelRendererComponent._RendererAndTag

		UnityEngine.Transform transform = base.transform
		ProjectM.RendererTagAsset defaultRendererTag = this.DefaultRendererTag

		ProjectM.Hybrid.HybridModelRendererComponent.GetRendererAndTags(transform, defaultRendererTag, _RendererAndTag2) //(Transform transform, RendererTagAsset currentTag, List`1 renderers)
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag> _RendererAndTag3 = ProjectM.Hybrid.HybridModelRendererComponent._RendererAndTag
		System.Int32 _size = _RendererAndTag3._size
		System.Int32[] local13 = new System.Int32[_size]
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag> _RendererAndTag4 = ProjectM.Hybrid.HybridModelRendererComponent._RendererAndTag
		System.Int32 _size2 = _RendererAndTag4._size
		UnityEngine.Renderer[] local17 = new UnityEngine.Renderer[_size2]
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag> _RendererAndTag5 = ProjectM.Hybrid.HybridModelRendererComponent._RendererAndTag
		System.Int32 _size3 = _RendererAndTag5._size
		ProjectM.Hybrid.HybridRendererCustomizationTagEnum[] local20 = new ProjectM.Hybrid.HybridRendererCustomizationTagEnum[_size3]
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag> _RendererAndTag6 = ProjectM.Hybrid.HybridModelRendererComponent._RendererAndTag
		System.Int32 _size4 = _RendererAndTag6._size
		ProjectM.Hybrid.HybridRendererNPCCustomizationTagEnum[] local24 = new ProjectM.Hybrid.HybridRendererNPCCustomizationTagEnum[_size4]
		System.Int64 local26 = 32

		while (local2 < local24.Length)
		    System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag> _RendererAndTag7 = ProjectM.Hybrid.HybridModelRendererComponent._RendererAndTag
		    ulong local28 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean != False)

		        UnityEngine.GameObject gameObject = .gameObject

		        System.String string = System.String.Format()

		        UnityEngine.GameObject gameObject2 = .gameObject

		        UnityEngine.Debug.LogError(string, gameObject2) //(Object message, Object context)
		    endif
            

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		    if (boolean2 == False)
                goto INSN_1833C92D2
            endif

		    INSN_1833C92D2:
		    throw new System.IndexOutOfRangeException()
		    System.Int64 local45 = 0x2001

		    .renderingLayerMask = local45

		    System.Boolean boolean3 = .TryGetComponent<ProjectM.Hybrid.HybridCustomizationTagComponent>(local2) //(T& component)

		    if (boolean3 == False)
                goto INSN_1833C93A0
            endif
		      = local2.

		    INSN_1833C93A0:

		    System.Boolean boolean4 = .TryGetComponent<ProjectM.Hybrid.HybridNPCCustomizationTagComponent>(local2) //(T& component)

		    if (boolean4 == False)
                goto INSN_1833C93ED
            endif
		      = local2.

		    INSN_1833C93ED:
		    local2 += 1
		    local26 += 16
		endwhile
        

		if ( == 4)
            goto INSN_1833C942E
        endif

		if ( != local2)
            goto INSN_1833C942E
        endif

		INSN_1833C942E:
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag> _RendererAndTag8 = ProjectM.Hybrid.HybridModelRendererComponent._RendererAndTag
		System.Int32 _size5 = _RendererAndTag8._size
		ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial[] local50 = new ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial[_size5]
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag> _RendererAndTag9 = ProjectM.Hybrid.HybridModelRendererComponent._RendererAndTag

		if (local2 >= )
            goto INSN_1833C9575
        endif
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag> _RendererAndTag10 = ProjectM.Hybrid.HybridModelRendererComponent._RendererAndTag
		ulong local53 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _RendererAndTag10._items

		[instruction error - managed method being called is null]
		ulong local56 = 0

		UnityEngine.Rendering.ShadowCastingMode shadowCastingMode = _RendererAndTag10.shadowCastingMode
		System.Int32 2 = 2
		System.Int32 0 = 0
		System.Int32 0 = 0
		local2 += 1
		local26 += 16

		INSN_1833C9575:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void SetRendererEnabledState(System.Boolean state)
		ulong local3 = 0
		ulong local4 = 0

		if (this._RendererEnabledState != state)
		    UnityEngine.Renderer[] renderers = this.Renderers

		    while (local4 < renderers.Length)
		        UnityEngine.Renderer renderer = renderers[local4]

		        System.Boolean boolean = this.RendererExists(renderer, local4) //(Renderer renderer, Int32 index)

		        if (boolean != False)
		            UnityEngine.Renderer[] renderers2 = this.Renderers
		            UnityEngine.Renderer renderer2 = renderers2[local4]

		            renderer2.enabled = state
		        endif
                
		        local4 += 1
		        UnityEngine.Renderer[] renderers3 = this.Renderers
		    endwhile
            
		    System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _NestedRenderers = this._NestedRenderers

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_1833CAB91
            endif

		    local3.SetRendererEnabledState(state) //(Boolean state)

		    INSN_1833CAB91:

		    .Dispose()

		    if (local18 != 0)
                goto INSN_1833CAC23
            endif
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void RestoreMaterial(UnityEngine.Renderer renderer)

		this.RestoreMaterialInternal()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void SetOriginalMaterialForRendererNotNested(UnityEngine.Renderer renderer, UnityEngine.Material material)
		ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial[] originalMaterials = this.OriginalMaterials
		ulong local4 = 0

		while (local4 < originalMaterials.Length)
		    System.Int32 0 = 0
		    ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial local5 = originalMaterials[]

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean != False)
		        ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial[] originalMaterials2 = this.OriginalMaterials
		         += 
		        originalMaterials2[1] = material
		    endif
            
		    ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial[] originalMaterials3 = this.OriginalMaterials
		    local4 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void RestoreMaterialInternal(UnityEngine.Renderer renderer, System.Boolean& foundRenderer)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		foundRenderer.m_value = local3
		ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial[] originalMaterials = this.OriginalMaterials

		while (local4 < originalMaterials.Length)
		    System.Int32 0 = 0
		    ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial originalMaterial = originalMaterials[]

		    System.Boolean boolean = UnityEngine.Object.op_Equality()
		    ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial[] originalMaterials2 = this.OriginalMaterials

		    if (boolean == False)
		        local4 += 1
		    endwhile
            
		    goto INSN_1833CA453
            
		    System.Int32 0 = 0

		    renderer.set_sharedMaterial()
		    ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial[] originalMaterials3 = this.OriginalMaterials
		    System.Int32 0 = 0

		    renderer.shadowCastingMode = 0
		    return

		    INSN_1833CA453:
		    System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _NestedRenderers = this._NestedRenderers

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_1833CA4BC
            endif

		    if (constant30 != 0)
                goto INSN_1833CA484
            endif

		    local3.RestoreMaterialInternal(renderer, foundRenderer) //(Renderer renderer, Boolean& foundRenderer)

		    INSN_1833CA4BC:

		    .Dispose()

		    if (local18 != 0)
                goto INSN_1833CA549
            endif
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void AddOtherPropertiesToBlock(UnityEngine.Renderer renderer, UnityEngine.MaterialPropertyBlock block)
		ulong local3 = 0

		if (this.NPCCustomizationColors == local3)

		    if (this.CustomizationColors != local3)

		        System.Boolean boolean = renderer.TryGetComponent<ProjectM.Hybrid.HybridCustomizationTagComponent>(local3) //(T& component)

		        if (boolean != False)
		              = local3.

		            this.SetCustomizationColorToBlock(local3, block) //(HybridRendererCustomizationTagEnum customizationTags, MaterialPropertyBlock block)
		        endif
                
		        return
		    endif
            

		    System.Boolean boolean2 = renderer.TryGetComponent<ProjectM.Hybrid.HybridNPCCustomizationTagComponent>(local3) //(T& component)

		    if (boolean2 != False)
		          = local3.

		        this.SetNPCCustomizationColorToBlock(local3, block) //(HybridRendererNPCCustomizationTagEnum customizationTags, MaterialPropertyBlock block)
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void UpdateCustomizationColors()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		if (this.CustomizationColors != local1)
		    UnityEngine.Renderer[] renderers = this.Renderers

		    while (local2 < renderers.Length)
		        ProjectM.Hybrid.HybridRendererCustomizationTagEnum[] _CustomizationTags = this._CustomizationTags
		        ProjectM.Hybrid.HybridRendererCustomizationTagEnum hybridRendererCustomizationTagEnum = _CustomizationTags[local2]

		        if (hybridRendererCustomizationTagEnum != 0)
		            UnityEngine.MaterialPropertyBlock _Block = ProjectM.Hybrid.HybridModelRendererComponent._Block

		            _Block.Clear()
		            UnityEngine.MaterialPropertyBlock _Block2 = ProjectM.Hybrid.HybridModelRendererComponent._Block
		            System.Int32 local10 = hybridRendererCustomizationTagEnum.value__

		            this.SetCustomizationColorToBlock()
		            UnityEngine.Renderer[] renderers2 = this.Renderers
		            UnityEngine.Renderer renderer = renderers2[local2]
		            UnityEngine.MaterialPropertyBlock _Block3 = ProjectM.Hybrid.HybridModelRendererComponent._Block

		            renderer.Internal_SetPropertyBlock(_Block3) //(MaterialPropertyBlock properties)
		        endif
                
		        local2 += 1
		    endwhile
            
		    System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _NestedRenderers = this._NestedRenderers

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean == False)
                goto INSN_1833CAE3C
            endif

		    local1.UpdateCustomizationColors()

		    INSN_1833CAE3C:

		    .Dispose()

		    if (local21 != 0)
                goto INSN_1833CAF06
            endif
		else
		    ulong local23 = 0

		    System.String string = System.String.Format("CustomizationColors {0}", local23) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void SetCustomizationColorToBlock(ProjectM.Hybrid.HybridRendererCustomizationTagEnum customizationTags, UnityEngine.MaterialPropertyBlock block)
		System.Int32 local3 = customizationTags.value__

		if (local3 != 0)

		    if (local3 > 2)
		        ProjectM.Hybrid.CustomizationColors customizationColors = this.CustomizationColors
		        UnityEngine.Color hairColor = customizationColors.HairColor
		        System.Int32 baseColor = ProjectM.Hybrid.HybridModelRendererComponent.BaseColor

		        block.SetColor(baseColor, hairColor) //(Int32 nameID, Color value)
		    endif
            

		    if (local3 <= 1)
                goto INSN_1833CA687
            endif
		    ProjectM.Hybrid.CustomizationColors customizationColors2 = this.CustomizationColors
		    UnityEngine.Color skinColor = customizationColors2.SkinColor
		    System.Int32 baseColor2 = ProjectM.Hybrid.HybridModelRendererComponent.BaseColor

		    block.SetColor(baseColor2, skinColor) //(Int32 nameID, Color value)

		    INSN_1833CA687:

		    if (local3 <= 4)
                goto INSN_1833CA6E5
            endif
		    ProjectM.Hybrid.CustomizationColors customizationColors3 = this.CustomizationColors
		    UnityEngine.Color eyeColor = customizationColors3.EyeColor
		    System.Int32 emissiveColor = ProjectM.Hybrid.HybridModelRendererComponent.EmissiveColor

		    block.SetColor(emissiveColor, eyeColor) //(Int32 nameID, Color value)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void AddOtherNPCPropertiesToBlock(UnityEngine.Renderer renderer, UnityEngine.MaterialPropertyBlock block)
		ulong local3 = 0

		if (this.NPCCustomizationColors == local3)

		    if (this.CustomizationColors != local3)

		        System.Boolean boolean = renderer.TryGetComponent<ProjectM.Hybrid.HybridCustomizationTagComponent>(local3) //(T& component)

		        if (boolean != False)
		              = local3.

		            this.SetCustomizationColorToBlock(local3, block) //(HybridRendererCustomizationTagEnum customizationTags, MaterialPropertyBlock block)
		        endif
                
		        return
		    endif
            

		    System.Boolean boolean2 = renderer.TryGetComponent<ProjectM.Hybrid.HybridNPCCustomizationTagComponent>(local3) //(T& component)

		    if (boolean2 != False)
		          = local3.

		        this.SetNPCCustomizationColorToBlock(local3, block) //(HybridRendererNPCCustomizationTagEnum customizationTags, MaterialPropertyBlock block)
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void UpdateNPCCustomizationColors()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		if (this.NPCCustomizationColors != local1)
		    UnityEngine.Renderer[] renderers = this.Renderers

		    while (local2 < renderers.Length)
		        ProjectM.Hybrid.HybridRendererNPCCustomizationTagEnum[] _NPCCustomizationTags = this._NPCCustomizationTags
		        ProjectM.Hybrid.HybridRendererNPCCustomizationTagEnum hybridRendererNPCCustomizationTagEnum = _NPCCustomizationTags[local2]

		        if (hybridRendererNPCCustomizationTagEnum != 0)
		            UnityEngine.MaterialPropertyBlock _Block = ProjectM.Hybrid.HybridModelRendererComponent._Block

		            _Block.Clear()
		            UnityEngine.MaterialPropertyBlock _Block2 = ProjectM.Hybrid.HybridModelRendererComponent._Block
		            System.Int32 local10 = hybridRendererNPCCustomizationTagEnum.value__

		            this.SetNPCCustomizationColorToBlock()
		            UnityEngine.Renderer[] renderers2 = this.Renderers
		            UnityEngine.Renderer renderer = renderers2[local2]
		            UnityEngine.MaterialPropertyBlock _Block3 = ProjectM.Hybrid.HybridModelRendererComponent._Block

		            renderer.Internal_SetPropertyBlock(_Block3) //(MaterialPropertyBlock properties)
		        endif
                
		        local2 += 1
		    endwhile
            
		    System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _NestedRenderers = this._NestedRenderers

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean == False)
                goto INSN_1833CB12C
            endif

		    local1.UpdateNPCCustomizationColors()

		    INSN_1833CB12C:

		    .Dispose()

		    if (local21 != 0)
                goto INSN_1833CB1F6
            endif
		else
		    ulong local23 = 0

		    System.String string = System.String.Format("NPC CustomizationColors {0}", local23) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void SetNPCCustomizationColorToBlock(ProjectM.Hybrid.HybridRendererNPCCustomizationTagEnum customizationTags, UnityEngine.MaterialPropertyBlock block)
		System.Int32 local3 = customizationTags.value__

		if (local3 != 0)

		    if (local3 > 2)
		        ProjectM.Hybrid.NPCCustomizationColors nPCCustomizationColors = this.NPCCustomizationColors
		        UnityEngine.Color hairColor = nPCCustomizationColors.HairColor
		        System.Int32 hairColor2 = ProjectM.Hybrid.HybridModelRendererComponent.HairColor

		        block.SetColor(hairColor2, hairColor) //(Int32 nameID, Color value)
		    endif
            

		    if (local3 <= 1)
                goto INSN_1833CA809
            endif
		    ProjectM.Hybrid.NPCCustomizationColors nPCCustomizationColors2 = this.NPCCustomizationColors
		    UnityEngine.Color skinColor = nPCCustomizationColors2.SkinColor
		    System.Int32 skinColor2 = ProjectM.Hybrid.HybridModelRendererComponent.SkinColor

		    block.SetColor(skinColor2, skinColor) //(Int32 nameID, Color value)

		    INSN_1833CA809:

		    if (local3 <= 4)
                goto INSN_1833CA870
            endif
		    ProjectM.Hybrid.NPCCustomizationColors nPCCustomizationColors3 = this.NPCCustomizationColors
		    UnityEngine.Color eyeColor = nPCCustomizationColors3.EyeColor
		    System.Int32 eyeColor2 = ProjectM.Hybrid.HybridModelRendererComponent.EyeColor

		    block.SetColor(eyeColor2, eyeColor) //(Int32 nameID, Color value)

		    INSN_1833CA870:

		    if (local3 <= 8)
                goto INSN_1833CA8CF
            endif
		    ProjectM.Hybrid.NPCCustomizationColors nPCCustomizationColors4 = this.NPCCustomizationColors
		    UnityEngine.Color extraColor = nPCCustomizationColors4.ExtraColor
		    System.Int32 extraColor2 = ProjectM.Hybrid.HybridModelRendererComponent.ExtraColor

		    block.SetColor(extraColor2, extraColor) //(Int32 nameID, Color value)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void AddHybridRenderer(ProjectM.Hybrid.HybridModelRendererComponent hybridRenderer)
		System.Boolean _RendererEnabledState = this._RendererEnabledState

		hybridRenderer.SetRendererEnabledState(_RendererEnabledState) //(Boolean state)
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _NestedRenderers = this._NestedRenderers

		_NestedRenderers.Add(hybridRenderer) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void RemoveHybridRenderer(ProjectM.Hybrid.HybridModelRendererComponent hybridRenderer)

		if (constant1 == 0)
		endif
        
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _NestedRenderers = this._NestedRenderers

		System.Boolean boolean = _NestedRenderers.Remove(hybridRenderer) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	UnityEngine.Material GetOriginalMaterialForRenderer(UnityEngine.Renderer renderer)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial[] originalMaterials = this.OriginalMaterials

		while (local3 < originalMaterials.Length)
		    System.Int32 0 = 0
		    ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial originalMaterial = originalMaterials[]

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean == False)
		        local3 += 1
		        ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial[] originalMaterials2 = this.OriginalMaterials
		    endwhile
            
		    goto INSN_1833C9B76
            
		    ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial[] originalMaterials3 = this.OriginalMaterials
		    System.Int32 0 = 0
		    return 0

		    INSN_1833C9B76:
		    System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _NestedRenderers = this._NestedRenderers

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_1833C9C34
            endif

		    UnityEngine.Material originalMaterialForRenderer = local2.GetOriginalMaterialForRenderer(renderer) //(Renderer renderer)
		    ulong local17 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(originalMaterialForRenderer, local17) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_1833C9BB0
            endif
		    local3 += 1

		    INSN_1833C9C34:
		    local3 += 1

		    .Dispose()

		    if (local3 != 0)
                goto INSN_1833C9CD8
            endif

		    if (local3 == 0)
                goto INSN_1833C9C93
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1833C9C93:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void GetAllRenderers(System.Collections.Generic.List`1<UnityEngine.Renderer> renderers)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		UnityEngine.Renderer[] renderers = this.Renderers

		while (local3 < renderers.Length)
		    UnityEngine.Renderer local6 = renderers[]

		    System.Boolean boolean = this.RendererExists(local6, local3) //(Renderer renderer, Int32 index)

		    if (boolean != False)
		        UnityEngine.Renderer[] renderers2 = this.Renderers
		        UnityEngine.Renderer local9 = renderers2[]

		        renderers.Add(local9) //(T item)
		    endif
            
		    local3 += 1
		    UnityEngine.Renderer[] renderers3 = this.Renderers
		endwhile
        
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _NestedRenderers = this._NestedRenderers

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_1833C9980
        endif

		local2.GetAllRenderers(renderers) //(List`1 renderers)

		INSN_1833C9980:

		.Dispose()

		if (local16 != 0)
            goto INSN_1833C9A02
        endif
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void GetAllMasks(System.Collections.Generic.List`1<System.Int32> masks)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Int32[] masks = this.Masks

		if (local3 < masks.Length)
		    UnityEngine.Renderer[] renderers = this.Renderers
		    UnityEngine.Renderer renderer = renderers[local3]

		    System.Boolean boolean = this.RendererExists(renderer, local3) //(Renderer renderer, Int32 index)

		    if (boolean != False)
		        System.Int32[] masks2 = this.Masks
		        System.Int32 int32 = masks2[local3]

		        masks.Add(int32) //(T item)
		    endif
            
		    local3 += 1
		endif
        
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _NestedRenderers = this._NestedRenderers

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_1833C9764
        endif

		local2.GetAllMasks(masks) //(List`1 masks)

		INSN_1833C9764:

		.Dispose()

		if (local16 != 0)
            goto INSN_1833C97E0
        endif
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void GetRenderersWithMask(System.Collections.Generic.List`1<UnityEngine.Renderer> renderers, System.Int32 rendererTagMask)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int32[] masks = this.Masks

		while (local4 < masks.Length)

		    if ("{il2cpp array field local5->}" != rendererTagMask)
		        UnityEngine.Renderer[] renderers = this.Renderers
		        UnityEngine.Renderer local8 = renderers[]

		        System.Boolean boolean = this.RendererExists(local8, local4) //(Renderer renderer, Int32 index)

		        if (boolean != False)
		            UnityEngine.Renderer[] renderers2 = this.Renderers
		            UnityEngine.Renderer local11 = renderers2[]

		            renderers.Add(local11) //(T item)
		        endif
                
		        local4 += 1
		        System.Int32[] masks2 = this.Masks
		    endwhile
            
		    System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _NestedRenderers = this._NestedRenderers

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_1833CA0A3
            endif

		    local3.GetRenderersWithMask(renderers, rendererTagMask) //(List`1 renderers, Int32 rendererTagMask)

		    INSN_1833CA0A3:

		    .Dispose()

		    if (local18 != 0)
                goto INSN_1833CA140
            endif
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Boolean RendererExists(UnityEngine.Renderer renderer, System.Int32 index)
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(renderer, local4) //(Object x, Object y)

		if (boolean == False)
		    return True
		endif
        

		System.String name = base.name

		System.String string = System.String.Format("A renderer on {0} is null with index: {1}.", name, name) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local11 = 0
		return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void GetRenderTags(System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag> renderers)

		UnityEngine.Transform transform = base.transform
		ProjectM.RendererTagAsset defaultRendererTag = this.DefaultRendererTag

		ProjectM.Hybrid.HybridModelRendererComponent.GetRendererAndTags(transform, defaultRendererTag, renderers) //(Transform transform, RendererTagAsset currentTag, List`1 renderers)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	static System.Void GetRendererAndTags(UnityEngine.Transform transform, ProjectM.RendererTagAsset currentTag, System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag> renderers)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = transform.TryGetComponent<ProjectM.RendererTagComponent>(local3) //(T& component)

		if (boolean != False)
		      = local3.
		endif
        

		System.Boolean boolean2 = transform.TryGetComponent<UnityEngine.Renderer>(local3) //(T& component)

		if (boolean2 == False)
            goto INSN_1833C9E7C
        endif

		renderers.Add(local3) //(T item)

		INSN_1833C9E7C:

		System.Int32 childCount = transform.childCount

		if (local3 >= childCount)
            goto INSN_1833C9ED4
        endif

		UnityEngine.Transform child = transform.GetChild(local3) //(Int32 index)

		ProjectM.Hybrid.HybridModelRendererComponent.GetRendererAndTags(child, currentTag, renderers) //(Transform transform, RendererTagAsset currentTag, List`1 renderers)
		local3 += 1

		INSN_1833C9ED4:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void AddComponent(Unity.Entities.World world, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.Entity hybridEntity)

		Unity.Entities.EntityManager entityManager = world.EntityManager

		.AddComponentObject(hybridEntity, this) //(Entity entity, Object componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	static System.Void Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> list = new System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent>()

		list..ctor()
		this._NestedRenderers = list
		this._RendererEnabledState = True

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelRendererComponent
	static System.Void .cctor()
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag> list = new System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag>()

		list..ctor()
		ProjectM.Hybrid.HybridModelRendererComponent._RendererAndTag = list

		System.Int32 int32 = UnityEngine.Shader.PropertyToID("_BaseColor") //(String name)
		ProjectM.Hybrid.HybridModelRendererComponent.BaseColor = int32

		System.Int32 int322 = UnityEngine.Shader.PropertyToID("_EmissiveColor") //(String name)
		ProjectM.Hybrid.HybridModelRendererComponent.EmissiveColor = int322

		System.Int32 int323 = UnityEngine.Shader.PropertyToID("_SkinColor") //(String name)
		ProjectM.Hybrid.HybridModelRendererComponent.SkinColor = int323

		System.Int32 int324 = UnityEngine.Shader.PropertyToID("_HairColor") //(String name)
		ProjectM.Hybrid.HybridModelRendererComponent.HairColor = int324

		System.Int32 int325 = UnityEngine.Shader.PropertyToID("_EyeColor") //(String name)
		ProjectM.Hybrid.HybridModelRendererComponent.EyeColor = int325

		System.Int32 int326 = UnityEngine.Shader.PropertyToID("_ExtraColor") //(String name)
		ProjectM.Hybrid.HybridModelRendererComponent.ExtraColor = int326
		return


