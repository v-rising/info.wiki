Type: MaterialPropertySystem_Dots


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem_Dots
	System.Void OnCreate()
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/EntityAndDataIndex> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/EntityAndDataIndex>()

		list..ctor()
		this._EntitiesAndDataIndex = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.ChangeData> list2 = new System.Collections.Generic.List`1<ProjectM.Sequencer.ChangeData>()

		list2..ctor()
		this._ChangeData = list2
		System.Collections.Generic.HashSet`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/LastFrameEntry> hashSet = new System.Collections.Generic.HashSet`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/LastFrameEntry>()

		hashSet..ctor()
		this._UsedThisFrame = hashSet
		System.Collections.Generic.HashSet`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/LastFrameEntry> hashSet2 = new System.Collections.Generic.HashSet`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/LastFrameEntry>()

		hashSet2..ctor()
		this._UsedLastFrame = hashSet2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem_Dots
	System.Void AddChange(Unity.Entities.Entity entity, System.Int32 importance, ProjectM.Sequencer.ChangeData& change)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .Exists(entity) //(Entity entity)

		Unity.Assertions.Assert.IsTrue(boolean) //(Boolean condition)
		System.Collections.Generic.List`1<ProjectM.Sequencer.ChangeData> _ChangeData = this._ChangeData
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/EntityAndDataIndex> _EntitiesAndDataIndex = this._EntitiesAndDataIndex
		System.Int32 _size = _ChangeData._size

		_EntitiesAndDataIndex.Add()
		System.Collections.Generic.List`1<ProjectM.Sequencer.ChangeData> _ChangeData2 = this._ChangeData
		System.Int32 rendererMask = change.RendererMask
		System.Single floatValue = change.FloatValue
		  = change.
		System.Byte byte0010 = change.PropertyName.bytes.offset0016.byte0010
		System.Byte byte00102 = change.PropertyName.bytes.offset0032.byte0010
		System.Byte byte0058 = change.PropertyName.bytes.byte0058

		_ChangeData2.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem_Dots
	System.Void OnUpdate()
		. = 18446744073709551614
		System.Int32 100 = 100
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.HashSet`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/LastFrameEntry> _UsedThisFrame = this._UsedThisFrame

		_UsedThisFrame.Clear()
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/EntityAndDataIndex> _EntitiesAndDataIndex = this._EntitiesAndDataIndex

		_EntitiesAndDataIndex.Sort()
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/EntityAndDataIndex> _EntitiesAndDataIndex2 = this._EntitiesAndDataIndex
		System.Int32 32 = 32

		while (local2 < )
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<ProjectM.Sequencer.ChangeData> _ChangeData = this._ChangeData
		    ulong local10 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Int64 local11 = constant43 * 100
		    T[] _items = _ChangeData._items
		     local13 = _items[local11]
		     local14 = _items[local11]
		     local15 = _items[local11]
		     local16 = _items[local11]
		     local17 = _items[local11]
		     local18 = _items[local11]
		     local19 = _items[local11]

		    System.String string = .ToString()
		    ulong local22 = 0

		    System.Int32 int32 = UnityEngine.Shader.PropertyToID(string) //(String name)

		    if ( == 0)

		        if (constant47 > 7)
                    goto INSN_184C2D180
                endif
		        local22 += constant49

		        this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_BlinkColor>()

		        this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_AlphaMultiply>()

		        this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_DitherAlpha>()

		        this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_DissolveColor>()

		        this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_DissolveHeightMultiplier>()

		        this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_RustleForceVector>()

		        this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_RustleAnimationTime>()

		        this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_OverlappingAnimationTime>()
		    else

		        System.Int32 int322 = UnityEngine.Shader.PropertyToID("_BlinkColor") //(String name)

		        if (int32 != int322)
                    goto INSN_184C2CD6F
                endif

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean = .HasComponent<Unity.Entities.LinkedEntityGroup>()

		        if (boolean != False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		            System.Int32 length = .Length

		            if (length > 0)

		                Unity.Entities.LinkedEntityGroup item = .Item

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                System.Boolean boolean2 = .HasComponent<ProjectM.Presentation.ShaderProperty_BlinkColor>()

		                if (boolean2 != False)

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                    .SetComponentData<ProjectM.Presentation.ShaderProperty_BlinkColor>()
		                endif
                        
		                local2 += 1

		                System.Int32 length2 = .Length
		            endif
                    
		        endif
                
		    endif
            
		    System.Collections.Generic.HashSet`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/LastFrameEntry> _UsedThisFrame2 = this._UsedThisFrame

		    System.Boolean boolean3 = _UsedThisFrame2.Contains()

		    if (boolean3 != False)
                goto INSN_184C2CD50
            endif
		    System.Collections.Generic.HashSet`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/LastFrameEntry> _UsedThisFrame3 = this._UsedThisFrame

		    System.Boolean boolean4 = _UsedThisFrame3.Add()

		    INSN_184C2CD50:
		    local2 += 1
		     += 16
		    System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/EntityAndDataIndex> _EntitiesAndDataIndex3 = this._EntitiesAndDataIndex
		endwhile
        
		goto INSN_184C2CD79
        

		INSN_184C2CD79:
		System.Collections.Generic.HashSet`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/LastFrameEntry> _UsedLastFrame = this._UsedLastFrame

		System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()
		T _current = enumerator._current

		System.Boolean boolean5 = .MoveNext()

		if (boolean5 == False)
            goto INSN_184C2D0B4
        endif
		System.Collections.Generic.HashSet`1<ProjectM.Sequencer.MaterialPropertySystem_Dots/LastFrameEntry> _UsedThisFrame4 = this._UsedThisFrame

		System.Boolean boolean6 = _UsedThisFrame4.Contains()

		if (boolean6 != False)
            goto INSN_184C2CDD0
        endif

		if ( != boolean6)
            goto INSN_184C2CF77
        endif

		if (constant115 > 7)
            goto INSN_184C2D1D1
        endif
		_UsedThisFrame4 += constant91
		ulong local58 = 0

		this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_BlinkColor>()

		this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_AlphaMultiply>()

		this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_DitherAlpha>()
		ulong local59 = 0

		this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_DissolveColor>()

		this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_DissolveHeightMultiplier>()
		ulong local61 = 0

		this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_RustleForceVector>()

		this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_RustleAnimationTime>()

		this.SetComponentAndAddIfMissing<ProjectM.Presentation.ShaderProperty_OverlappingAnimationTime>()

		INSN_184C2CF77:

		System.Int32 int323 = UnityEngine.Shader.PropertyToID("_BlinkColor") //(String name)

		if (local3 != int323)
            goto INSN_184C2CDD0
        endif

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		System.Boolean boolean7 = .HasComponent<Unity.Entities.LinkedEntityGroup>()

		if (boolean7 == False)
            goto INSN_184C2CDD0
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer2 = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		System.Int32 length3 = .Length

		if (local2 >= length3)
            goto INSN_184C2D0A8
        endif

		Unity.Entities.LinkedEntityGroup item2 = .Item

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		System.Boolean boolean8 = .HasComponent<ProjectM.Presentation.ShaderProperty_BlinkColor>()

		if (boolean8 == False)
            goto INSN_184C2D0A1
        endif
		ulong local78 = 0

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		.SetComponentData<ProjectM.Presentation.ShaderProperty_BlinkColor>()

		INSN_184C2D0A1:
		local2 += 1

		INSN_184C2D0A8:

		INSN_184C2D0B4:

		.Dispose()

		if (local81 != 0)
            goto INSN_184C2D20F
        endif

		.Clear()

		.UnionWith()

		.Clear()

		.Clear()
		return
		throw new System.NullReferenceException()

		INSN_184C2D180:
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()

		INSN_184C2D1D1:
		System.NotImplementedException notImplementedException2 = new System.NotImplementedException()

		notImplementedException2..ctor()
		throw new System.NullReferenceException()

		INSN_184C2D20F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem_Dots
	System.Void SetComponentAndAddIfMissing(Unity.Entities.Entity entity, T value)
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.HasComponent<ProjectM.WallpaperInstanceBuffer>(entity) //(Entity entity)

		if (boolean != False)
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer> buffer = this.GetBuffer<ProjectM.WallpaperInstanceBuffer>(local8) //(Entity entity)

		    System.Int32 length = this.Length

		    if (length > 0)

		        T item = this.Item
		        ulong local13 = 0

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer> buffer2 = this.GetBuffer<ProjectM.WallpaperInstanceBuffer>(local13) //(Entity entity)
		        local4 += 1

		        System.Int32 length2 = this.Length
		    endif
            

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    System.Boolean boolean2 = this.HasComponent<Unity.Entities.LinkedEntityGroup>(entity) //(Entity entity)

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    if (boolean2 != False)
                goto INSN_181259A72
            endif

		    System.Boolean boolean3 = this.HasComponent<Unity.Rendering.RenderMesh>(entity) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_181259A4A
            endif

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager
		      = entityManager6.

		    System.Boolean boolean4 = this.HasComponent<Unity.Rendering.RenderMesh>(entity) //(Entity entity)
		    boolean2 = boolean4

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    if (boolean2 != False)
                goto INSN_181259A67
            endif

		    [instruction error - managed method being called is null]

		    INSN_181259A4A:
		    return

		    INSN_181259A67:
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    INSN_181259A72:

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer3 = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(entity) //(Entity entity)

		    System.Int32 length3 = this.Length

		    if (length3 <= 0)
                goto INSN_181259A4A
            endif

		    Unity.Entities.LinkedEntityGroup item2 = this.Item

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		    System.Boolean boolean5 = this.HasComponent<Unity.Rendering.RenderMesh>()

		    if (boolean5 == False)
                goto INSN_181259B77
            endif

		    Unity.Entities.EntityManager entityManager9 = base.EntityManager
		      = entityManager9.

		    System.Boolean boolean6 = this.HasComponent<Unity.Rendering.RenderMesh>()

		    Unity.Entities.EntityManager entityManager10 = base.EntityManager

		    if (boolean6 != False)
                goto INSN_181259B6E
            endif

		    [instruction error - managed method being called is null]
		    ulong local39 = 0

		    Unity.Entities.EntityManager entityManager11 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer4 = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local39) //(Entity entity)

		    INSN_181259B6E:

		    [instruction error - managed method being called is null]

		    INSN_181259B77:
		    local4 += 1

		    System.Int32 length4 = this.Length
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem_Dots
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem_Dots
	System.Void OnCreateForCompiler()

		base..ctor()
		return


