Type: <>c__DisplayClass1_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/<>c__DisplayClass1_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__0(ProjectM.HealthComponent healthComponent)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers = this.meshRenderers

		meshRenderers.Clear()
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers2 = this.meshRenderers

		healthComponent.GetComponentsInChildren<UnityEngine.MeshRenderer>(meshRenderers2) //(List`1 results)
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers3 = this.meshRenderers

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this = this.<>4__this

		    Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		      = entities.
		      = entities.

		    System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		    if (iEnumerator == 0)
                goto INSN_184727F68
            endif
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager = <>4__this2.DstEntityManager

		    System.Boolean boolean2 = .HasComponent<Unity.Rendering.RenderMesh>()

		    if (boolean2 != False)
		    endwhile
            
		    goto INSN_184728029
            
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager2 = <>4__this3.DstEntityManager
		    ulong local25 = 0

		    System.Boolean boolean3 = .AddComponentData<ProjectM.Presentation.ShaderProperty_BlinkColor>()

		    INSN_184727F68:
		    local3 += 1

		    if (iEnumerator == 0)
                goto INSN_184727FAE
            endif

		    INSN_184727FAE:

		    if (local25 != 0)
                goto INSN_18472802F
            endif

		    if (local3 != 0)
		        System.Int32 -1 = 4294967295

		        if ( == 159)
		        endif
                

		        .Dispose()

		        if (constant50 != 0)
                    goto INSN_18472803F
                endif
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_184728029:
		        throw new System.NullReferenceException()

		        INSN_18472802F:
		        throw new System.NullReferenceException()

		        INSN_18472803F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__1(ProjectM.BlueprintDataComponent blueprintDataComponent)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers = this.meshRenderers

		meshRenderers.Clear()
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers2 = this.meshRenderers

		blueprintDataComponent.GetComponentsInChildren<UnityEngine.MeshRenderer>(meshRenderers2) //(List`1 results)
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers3 = this.meshRenderers

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this = this.<>4__this

		    Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		      = entities.
		      = entities.

		    System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		    if (iEnumerator == 0)
                goto INSN_18472845A
            endif
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager = <>4__this2.DstEntityManager

		    System.Boolean boolean2 = .HasComponent<Unity.Rendering.RenderMesh>()

		    if (boolean2 != False)
		    endwhile
            
		    goto INSN_18472854C
            
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager2 = <>4__this3.DstEntityManager

		    System.Boolean boolean3 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DitherAlpha>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this4 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager3 = <>4__this4.DstEntityManager
		    ulong local29 = 0

		    System.Boolean boolean4 = .AddComponentData<ProjectM.Presentation.ShaderProperty_BlinkColor>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this5 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager4 = <>4__this5.DstEntityManager
		    ulong local34 = 0

		    System.Boolean boolean5 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DissolveColor>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this6 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager5 = <>4__this6.DstEntityManager

		    System.Boolean boolean6 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DissolveHeightMultiplier>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this7 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager6 = <>4__this7.DstEntityManager

		    System.Boolean boolean7 = .AddComponentData<ProjectM.Presentation.ShaderProperty_AlphaMultiply>()

		    INSN_18472845A:
		    local3 += 1

		    if (iEnumerator == 0)
                goto INSN_1847284AF
            endif

		    INSN_1847284AF:

		    if (local3 != 0)
                goto INSN_184728552
            endif

		    if (local3 != 0)
		        System.Int32 -1 = 4294967295

		        if ( == 327)
		        endif
                

		        .Dispose()

		        if (constant69 != 0)
                    goto INSN_184728562
                endif
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_18472854C:
		        throw new System.NullReferenceException()

		        INSN_184728552:
		        throw new System.NullReferenceException()

		        INSN_184728562:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__2(ProjectM.Physics.PhysicsRubbleAuthoring physicsRubbleAuthoring)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers = this.meshRenderers

		meshRenderers.Clear()
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers2 = this.meshRenderers

		physicsRubbleAuthoring.GetComponentsInChildren<UnityEngine.MeshRenderer>(meshRenderers2) //(List`1 results)
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers3 = this.meshRenderers

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this = this.<>4__this

		    Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		      = entities.
		      = entities.

		    System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		    if (iEnumerator == 0)
                goto INSN_184728848
            endif
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager = <>4__this2.DstEntityManager

		    System.Boolean boolean2 = .HasComponent<Unity.Rendering.RenderMesh>()

		    if (boolean2 != False)
		    endwhile
            
		    goto INSN_184728909
            
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager2 = <>4__this3.DstEntityManager
		    ulong local25 = 0

		    System.Boolean boolean3 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DissolveColor>()

		    INSN_184728848:
		    local3 += 1

		    if (iEnumerator == 0)
                goto INSN_18472888E
            endif

		    INSN_18472888E:

		    if (local25 != 0)
                goto INSN_18472890F
            endif

		    if (local3 != 0)
		        System.Int32 -1 = 4294967295

		        if ( == 159)
		        endif
                

		        .Dispose()

		        if (constant50 != 0)
                    goto INSN_18472891F
                endif
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_184728909:
		        throw new System.NullReferenceException()

		        INSN_18472890F:
		        throw new System.NullReferenceException()

		        INSN_18472891F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__3(ProjectM.Presentation.WallpaperVariationComponent wallpaperVariationComponent)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers = this.meshRenderers

		meshRenderers.Clear()
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers2 = this.meshRenderers

		wallpaperVariationComponent.GetComponentsInChildren<UnityEngine.MeshRenderer>(meshRenderers2) //(List`1 results)
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers3 = this.meshRenderers

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this = this.<>4__this

		    Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		      = entities.
		      = entities.

		    System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		    if (iEnumerator == 0)
                goto INSN_184728D3A
            endif
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager = <>4__this2.DstEntityManager

		    System.Boolean boolean2 = .HasComponent<Unity.Rendering.RenderMesh>()

		    if (boolean2 != False)
		    endwhile
            
		    goto INSN_184728E2C
            
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager2 = <>4__this3.DstEntityManager

		    System.Boolean boolean3 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DitherAlpha>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this4 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager3 = <>4__this4.DstEntityManager
		    ulong local29 = 0

		    System.Boolean boolean4 = .AddComponentData<ProjectM.Presentation.ShaderProperty_BlinkColor>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this5 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager4 = <>4__this5.DstEntityManager
		    ulong local34 = 0

		    System.Boolean boolean5 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DissolveColor>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this6 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager5 = <>4__this6.DstEntityManager

		    System.Boolean boolean6 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DissolveHeightMultiplier>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this7 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager6 = <>4__this7.DstEntityManager

		    System.Boolean boolean7 = .AddComponentData<ProjectM.Presentation.ShaderProperty_AlphaMultiply>()

		    INSN_184728D3A:
		    local3 += 1

		    if (iEnumerator == 0)
                goto INSN_184728D8F
            endif

		    INSN_184728D8F:

		    if (local3 != 0)
                goto INSN_184728E32
            endif

		    if (local3 != 0)
		        System.Int32 -1 = 4294967295

		        if ( == 327)
		        endif
                

		        .Dispose()

		        if (constant69 != 0)
                    goto INSN_184728E42
                endif
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_184728E2C:
		        throw new System.NullReferenceException()

		        INSN_184728E32:
		        throw new System.NullReferenceException()

		        INSN_184728E42:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__4(ProjectM.NetworkedSpawnChainChildAuthoring networkedSpawnChainChild)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers = this.meshRenderers

		meshRenderers.Clear()
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers2 = this.meshRenderers

		networkedSpawnChainChild.GetComponentsInChildren<UnityEngine.MeshRenderer>(meshRenderers2) //(List`1 results)
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers3 = this.meshRenderers

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this = this.<>4__this

		    Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		      = entities.
		      = entities.

		    System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		    if (iEnumerator == 0)
                goto INSN_18472925A
            endif
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager = <>4__this2.DstEntityManager

		    System.Boolean boolean2 = .HasComponent<Unity.Rendering.RenderMesh>()

		    if (boolean2 != False)
		    endwhile
            
		    goto INSN_18472934C
            
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager2 = <>4__this3.DstEntityManager

		    System.Boolean boolean3 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DitherAlpha>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this4 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager3 = <>4__this4.DstEntityManager
		    ulong local29 = 0

		    System.Boolean boolean4 = .AddComponentData<ProjectM.Presentation.ShaderProperty_BlinkColor>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this5 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager4 = <>4__this5.DstEntityManager
		    ulong local34 = 0

		    System.Boolean boolean5 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DissolveColor>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this6 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager5 = <>4__this6.DstEntityManager

		    System.Boolean boolean6 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DissolveHeightMultiplier>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this7 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager6 = <>4__this7.DstEntityManager

		    System.Boolean boolean7 = .AddComponentData<ProjectM.Presentation.ShaderProperty_AlphaMultiply>()

		    INSN_18472925A:
		    local3 += 1

		    if (iEnumerator == 0)
                goto INSN_1847292AF
            endif

		    INSN_1847292AF:

		    if (local3 != 0)
                goto INSN_184729352
            endif

		    if (local3 != 0)
		        System.Int32 -1 = 4294967295

		        if ( == 327)
		        endif
                

		        .Dispose()

		        if (constant69 != 0)
                    goto INSN_184729362
                endif
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_18472934C:
		        throw new System.NullReferenceException()

		        INSN_184729352:
		        throw new System.NullReferenceException()

		        INSN_184729362:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__5(ProjectM.ImpactMaterialComponent impactMaterialComponent)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers = this.meshRenderers

		meshRenderers.Clear()
		ProjectM.Sequencer.ImpactMaterialType type = impactMaterialComponent.Type

		if (type != 11)

		    if (type > 1)
                goto INSN_1847297EA
            endif
		endif
        
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers2 = this.meshRenderers

		impactMaterialComponent.GetComponentsInChildren<UnityEngine.MeshRenderer>(meshRenderers2) //(List`1 results)
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers3 = this.meshRenderers

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1847297BF
        endif
		ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this = this.<>4__this

		Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		  = entities.
		  = entities.

		System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		if (iEnumerator == 0)
            goto INSN_18472973F
        endif
		ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this2 = this.<>4__this

		Unity.Entities.EntityManager dstEntityManager = <>4__this2.DstEntityManager

		System.Boolean boolean2 = .HasComponent<Unity.Rendering.RenderMesh>()

		if (boolean2 != False)
		endwhile
        
		goto INSN_18472981C
        
		ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this3 = this.<>4__this

		Unity.Entities.EntityManager dstEntityManager2 = <>4__this3.DstEntityManager
		ulong local26 = 0

		System.Boolean boolean3 = .AddComponentData<ProjectM.Presentation.ShaderProperty_BlinkColor>()
		ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this4 = this.<>4__this

		Unity.Entities.EntityManager dstEntityManager3 = <>4__this4.DstEntityManager

		System.Boolean boolean4 = .AddComponentData<ProjectM.Presentation.ShaderProperty_RustleAnimationTime>()
		ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this5 = this.<>4__this

		Unity.Entities.EntityManager dstEntityManager4 = <>4__this5.DstEntityManager
		ulong local35 = 0

		System.Boolean boolean5 = .AddComponentData<ProjectM.Presentation.ShaderProperty_RustleForceVector>()
		ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this6 = this.<>4__this

		Unity.Entities.EntityManager dstEntityManager5 = <>4__this6.DstEntityManager

		System.Boolean boolean6 = .AddComponentData<ProjectM.Presentation.ShaderProperty_OverlappingAnimationTime>()

		INSN_18472973F:
		local3 += 1

		if (iEnumerator == 0)
            goto INSN_18472978C
        endif

		INSN_18472978C:

		if (local3 != 0)
            goto INSN_184729822
        endif

		if (local3 != 0)
		    System.Int32 -1 = 4294967295

		    if ( == 299)

		        INSN_1847297BF:

		        .Dispose()

		        if (local3 != 0)
                    goto INSN_184729832
                endif

		        INSN_1847297EA:
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_18472981C:
		        throw new System.NullReferenceException()

		        INSN_184729822:
		        throw new System.NullReferenceException()

		        INSN_184729832:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__6(UnityEngine.MeshRenderer meshRenderer)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<UnityEngine.MeshRenderer> meshRenderers = this.meshRenderers

		meshRenderers.Clear()
		ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this = this.<>4__this

		Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		  = entities.
		  = entities.

		System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		if (iEnumerator == 0)
            goto INSN_184729EE6
        endif
		ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this2 = this.<>4__this

		Unity.Entities.EntityManager dstEntityManager = <>4__this2.DstEntityManager

		System.Boolean boolean = .HasComponent<Unity.Rendering.RenderMesh>()

		if (boolean != False)
		endwhile
        
		goto INSN_184729F87
        
		ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this3 = this.<>4__this

		Unity.Entities.EntityManager dstEntityManager2 = <>4__this3.DstEntityManager

		Unity.Rendering.RenderMesh sharedComponentData = .GetSharedComponentData<Unity.Rendering.RenderMesh>()

		System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		if (boolean2 == False)

		    UnityEngine.Shader shader = .shader
		    System.Collections.Generic.Dictionary`2<UnityEngine.Shader,ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/CachedShaderEntry> shaderPropertyCache = this.shaderPropertyCache
		    throw new System.NullReferenceException()

		    if (local28 != 0)
                goto INSN_184729C72
            endif

		    System.Boolean boolean3 = .HasProperty("_BlinkColor") //(String name)

		    System.Boolean boolean4 = .HasProperty("_DissolveColor") //(String name)

		    System.Boolean boolean5 = .HasProperty("_DitherAlpha") //(String name)

		    System.Boolean boolean6 = .HasProperty("_RustleAnimationTime") //(String name)

		    System.Boolean boolean7 = .HasProperty("_AlphaMultiply") //(String name)
		    System.Collections.Generic.Dictionary`2<UnityEngine.Shader,ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/CachedShaderEntry> shaderPropertyCache2 = this.shaderPropertyCache

		    shaderPropertyCache2.Add()

		    INSN_184729C72:
		    System.Collections.Generic.Dictionary`2<UnityEngine.Shader,ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion/CachedShaderEntry> shaderPropertyCache3 = this.shaderPropertyCache

		    TValue item = .Item
		      = .

		    if (constant70 == 0)
                goto INSN_184729D0A
            endif
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this4 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager3 = <>4__this4.DstEntityManager
		    ulong local46 = 0

		    System.Boolean boolean8 = .AddComponentData<ProjectM.Presentation.ShaderProperty_BlinkColor>()

		    INSN_184729D0A:

		    if (boolean6 == False)
                goto INSN_184729DD7
            endif
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this5 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager4 = <>4__this5.DstEntityManager
		    ulong local51 = 0

		    System.Boolean boolean9 = .AddComponentData<ProjectM.Presentation.ShaderProperty_RustleAnimationTime>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this6 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager5 = <>4__this6.DstEntityManager
		    ulong local56 = 0

		    System.Boolean boolean10 = .AddComponentData<ProjectM.Presentation.ShaderProperty_RustleForceVector>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this7 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager6 = <>4__this7.DstEntityManager

		    System.Boolean boolean11 = .AddComponentData<ProjectM.Presentation.ShaderProperty_OverlappingAnimationTime>()

		    INSN_184729DD7:
		    ulong local62 = 0

		    if (boolean4 == False)
                goto INSN_184729E6A
            endif
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this8 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager7 = <>4__this8.DstEntityManager
		    ulong local66 = 0

		    System.Boolean boolean12 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DissolveColor>()
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this9 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager8 = <>4__this9.DstEntityManager

		    System.Boolean boolean13 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DissolveHeightMultiplier>()

		    INSN_184729E6A:

		    if (boolean5 == False)
                goto INSN_184729EA1
            endif
		    ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this10 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager9 = <>4__this10.DstEntityManager

		    System.Boolean boolean14 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DitherAlpha>()

		    INSN_184729EA1:

		    if (boolean7 != False)
		        ProjectM.Presentation.ShaderProperty_BlinkColor_Conversion <>4__this11 = this.<>4__this

		        Unity.Entities.EntityManager dstEntityManager10 = <>4__this11.DstEntityManager

		        System.Boolean boolean15 = .AddComponentData<ProjectM.Presentation.ShaderProperty_AlphaMultiply>()

		        INSN_184729EE6:

		        if (iEnumerator == 0)
                    goto INSN_184729F19
                endif

		        INSN_184729F19:

		        if (local80 != 0)
                    goto INSN_184729F8D
                endif
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_184729F87:
		        throw new System.NullReferenceException()

		        INSN_184729F8D:


