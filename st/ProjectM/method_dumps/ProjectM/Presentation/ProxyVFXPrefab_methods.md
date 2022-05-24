Type: ProxyVFXPrefab


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyVFXPrefab
	System.Object System.ICloneable.Clone()
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyVFXPrefab
	static ProjectM.Presentation.ProxyVFXPrefab CopyFrom(UnityEngine.VFX.VisualEffect[] visualEffects)
		ulong local2 = 0
		ulong local3 = 0

		if (visualEffects.Length != local2)
		    System.Int32 2 = 2
		    System.Int64 local5 = 0x10000

		    ..ctor(2, local5) //(Allocator allocator, Int32 chunkSize)

		    ProjectM.Presentation.ProxyVFXParticleSystemListBlobAsset proxyVFXParticleSystemListBlobAsset = .ConstructRoot<ProjectM.Presentation.ProxyVFXParticleSystemListBlobAsset>()
		    ProjectM.Presentation.ProxyVFXPrefab proxyVFXPrefab = new ProjectM.Presentation.ProxyVFXPrefab()

		    proxyVFXPrefab..ctor()
		    proxyVFXParticleSystemListBlobAsset.IsValid = True
		    System.Int32 length = visualEffects.Length

		    Unity.Entities.BlobBuilderArray`1<ProjectM.Presentation.ProxyVFXParticleSystemBlobAsset> blobBuilderArray = .Allocate<ProjectM.Presentation.ProxyVFXParticleSystemBlobAsset>()

		    if (local3 < visualEffects.Length)
		        UnityEngine.VFX.VisualEffect visualEffect = visualEffects[local3]

		        UnityEngine.VFX.VisualEffectAsset visualEffectAsset = visualEffect.visualEffectAsset

		        ProjectM.Presentation.ProxyVFXParticleSystemBlobAsset item = .Item
		        ulong local17 = 0
		        item.Parameters = local17
		        item.NameIndex = local17

		        ProjectM.Presentation.ProxyVFXParticleSystemBlobAsset item2 = .Item
		        item2.IsValid = False
		        ulong local20 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(visualEffectAsset, local20) //(Object x, Object y)

		        if (boolean == False)

		            ProjectM.Presentation.ProxyVFXParticleSystemBlobAsset item3 = .Item
		            item3.NameIndex = local3
		            System.Collections.Generic.List`1<System.String> names = proxyVFXPrefab.Names

		            System.String name = visualEffectAsset.name

		            names.Add(name) //(T item)
		            local3 += 1

		            ProjectM.Presentation.ProxyVFXParticleSystemBlobAsset item4 = .Item
		            item4.IsValid = True
		            System.Collections.Generic.List`1<UnityEngine.VFX.VFXExposedProperty> list = new System.Collections.Generic.List`1<UnityEngine.VFX.VFXExposedProperty>()

		            list..ctor()

		            visualEffectAsset.GetExposedProperties(list) //(List`1 exposedProperties)

		            ProjectM.Presentation.ProxyVFXParticleSystemBlobAsset item5 = .Item

		            Unity.Entities.BlobBuilderArray`1<ProjectM.Presentation.ProxyVFXParameter> blobBuilderArray2 = .Allocate<ProjectM.Presentation.ProxyVFXParameter>()

		            while (local3 < )
		                ulong local34 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                local3 += 2
		                local3 += local3
		                ulong local38 = 0
		                System.Collections.Generic.List`1<System.String> names2 = proxyVFXPrefab.Names

		                names2.Add()
		                local3 += 1

		                System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                [instruction error - managed method being called is null]

		                if (typeFromHandle == 0)

		                    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Vector2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    [instruction error - managed method being called is null]

		                    if (typeFromHandle2 == 0)

		                        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Vector3' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                        [instruction error - managed method being called is null]

		                        if (typeFromHandle3 == 0)

		                            System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Vector4' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                            [instruction error - managed method being called is null]

		                            if (typeFromHandle4 == 0)

		                                System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                [instruction error - managed method being called is null]

		                                if (typeFromHandle5 == 0)

		                                    System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'Boolean' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                    [instruction error - managed method being called is null]

		                                    if (typeFromHandle6 == 0)

		                                        System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'Gradient' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                        [instruction error - managed method being called is null]

		                                        if (typeFromHandle7 == 0)

		                                            System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'Texture' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                            [instruction error - managed method being called is null]

		                                            if (typeFromHandle8 == 0)

		                                                System.Type typeFromHandle9 = System.Type.GetTypeFromHandle({'AnimationCurve' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                                [instruction error - managed method being called is null]

		                                                if (typeFromHandle9 == 0)
                                                            goto INSN_184832D3C
                                                        endif
		                                                System.Collections.Generic.List`1<UnityEngine.AnimationCurve> curves = proxyVFXPrefab.Curves

		                                                UnityEngine.AnimationCurve animationCurve = visualEffect.GetAnimationCurve()

		                                                curves.Add(animationCurve) //(T item)

		                                                .Int1Value = local3
		                                                local3 += 1
		                                            else
		                                                System.Collections.Generic.List`1<UnityEngine.Texture> textures = proxyVFXPrefab.Textures

		                                                UnityEngine.Texture texture = visualEffect.GetTexture()

		                                                textures.Add(texture) //(T item)

		                                                .Int1Value = local3
		                                                local3 += 1
		                                            else

		                                                UnityEngine.Gradient gradient = visualEffect.GetGradient()
		                                                ulong local80 = 0

		                                                UnityEngine.GradientColorKey[] colorKeys = gradient.colorKeys

		                                                UnityEngine.GradientAlphaKey[] alphaKeys = gradient.alphaKeys

		                                                UnityEngine.GradientMode mode = gradient.mode
		                                                System.Collections.Generic.List`1<ProjectM.Presentation.ProxyVFXGradient> gradients = proxyVFXPrefab.Gradients

		                                                gradients.Add()

		                                                .Int1Value = local3
		                                                local3 += 1
		                                            else

		                                                System.Boolean bool = visualEffect.GetBool()

		                                                .BoolValue = bool
		                                            else

		                                                System.Int32 int = visualEffect.GetInt()

		                                                .Int1Value = int
		                                            else

		                                                UnityEngine.Vector4 vector4 = .GetVector4()

		                                                [instruction error - managed method being called is null]

		                                                .set_Float4Value()
		                                            else

		                                                UnityEngine.Vector3 vector3 = .GetVector3()
		                                                System.Single single = vector3.z

		                                                [instruction error - managed method being called is null]
		                                                  = single.

		                                                .set_Float3Value()
		                                            else

		                                                UnityEngine.Vector2 vector2 = visualEffect.GetVector2()

		                                                [instruction error - managed method being called is null]

		                                                .set_Float2Value()
		                                            else

		                                                System.Single float = visualEffect.GetFloat()

		                                                .Float1Value = float
		                                            endif
                                                    
		                                            System.Int64 local119 = 1

		                                            INSN_184832D3C:

		                                            ProjectM.Presentation.ProxyVFXParameter item6 = .Item
		                                            item6.ValueType = local115
		                                            item6.IsValid = local38

		                                            ProjectM.Presentation.ProxyVFXParameter item7 = .Item
		                                            item7.IsValid = local119
		                                            local3 += 1
		                                        endwhile
                                                
		                                    endif
                                            
		                                    local3 += 1
		                                endif
                                        

		                                Unity.Entities.BlobAssetReference`1<ProjectM.Presentation.ProxyVFXParticleSystemListBlobAsset> blobAssetReference = .CreateBlobAssetReference<ProjectM.Presentation.ProxyVFXParticleSystemListBlobAsset>()
		                                proxyVFXPrefab.ParticleSystemsBlobAssetRef = blobAssetReference
		                                local3 += 1

		                                .Dispose()

		                                if (constant180 != 0)
                                            goto INSN_184832EED
                                        endif

		                                if (local3 == 0)
                                            goto INSN_184832E4F
                                        endif
		                                System.Int32 -1 = 4294967295

		                                if ( != 0x45D)
                                            goto INSN_184832E4F
                                        endif
		                                return proxyVFXPrefab
		                            endif
                                    
		                            ProjectM.Presentation.ProxyVFXPrefab proxyVFXPrefab2 = new ProjectM.Presentation.ProxyVFXPrefab()

		                            proxyVFXPrefab2..ctor()
		                            throw new System.NullReferenceException()
		                            throw new System.IndexOutOfRangeException()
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
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()

		                            INSN_184832EED:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyVFXPrefab
	static System.Void CopyTo(UnityEngine.VFX.VisualEffect[] visualEffects, ProjectM.Presentation.ProxyVFXPrefab data)
		ulong local2 = 0

		if (visualEffects.Length != local2)

		    System.Boolean isCreated = .IsCreated

		    if (isCreated != False)

		        ProjectM.Presentation.ProxyVFXParticleSystemListBlobAsset value = .Value

		        if (value.IsValid != False)

		            if ( > 0)
		                ulong local5 = 0
		                ulong local6 = 0
		                System.Int32 length = visualEffects.Length

		                if (local6 < length)
		                    UnityEngine.VFX.VisualEffect visualEffect = visualEffects[local5]

		                    UnityEngine.VFX.VisualEffectAsset visualEffectAsset = visualEffect.visualEffectAsset
		                    ulong local12 = 0

		                    System.Boolean boolean = UnityEngine.Object.op_Equality(visualEffectAsset, local12) //(Object x, Object y)

		                    if (boolean == False)
		                        ulong local14 = 0

		                        if ( > local14)

		                            ProjectM.Presentation.ProxyVFXParticleSystemBlobAsset item = value.Item

		                            if (item.IsValid != False)
		                                System.Collections.Generic.List`1<System.String> names = data.Names

		                                ProjectM.Presentation.ProxyVFXParticleSystemBlobAsset item2 = value.Item
		                                UnityEngine.VFX.VisualEffect visualEffect2 = visualEffects[local5]

		                                UnityEngine.VFX.VisualEffectAsset visualEffectAsset2 = visualEffect2.visualEffectAsset

		                                System.String name = visualEffectAsset2.name

		                                [instruction error - managed method being called is null]

		                                if (name != 0)
                                            goto INSN_184833164
                                        endif
		                            endif
                                    
		                            local14 += 1
		                            local5 += 1

		                            INSN_184833164:

		                            if (local14 == -1)
                                        goto INSN_18483382A
                                    endif
		                            ulong local25 = 0

		                            ProjectM.Presentation.ProxyVFXParticleSystemBlobAsset item3 = value.Item

		                            if ( <= local25)
                                        goto INSN_18483382A
                                    endif

		                            ProjectM.Presentation.ProxyVFXParticleSystemBlobAsset item4 = value.Item

		                            ProjectM.Presentation.ProxyVFXParameter item5 = item4.Item
		                            System.Boolean isValid = item5.IsValid
		                            System.Boolean isValid2 = item5.IsValid

		                            if (isValid2 == False)
                                        goto INSN_18483380C
                                    endif

		                            if (constant45 > 9)
                                        goto INSN_18483380C
                                    endif
		                            isValid2 += constant47
		                            System.Collections.Generic.List`1<System.String> names2 = data.Names
		                            UnityEngine.VFX.VisualEffect visualEffect3 = visualEffects[local5]

		                            [instruction error - managed method being called is null]

		                            visualEffect3.SetFloat()
		                            System.Collections.Generic.List`1<System.String> names3 = data.Names
		                            UnityEngine.VFX.VisualEffect visualEffect4 = visualEffects[local5]

		                            [instruction error - managed method being called is null]

		                            [instruction error - managed method being called is null]

		                            visualEffect4.SetVector2()
		                            System.Collections.Generic.List`1<System.String> names4 = data.Names
		                            UnityEngine.VFX.VisualEffect visualEffect5 = visualEffects[local5]

		                            [instruction error - managed method being called is null]
		                              = visualEffect5.

		                            [instruction error - managed method being called is null]
		                              = visualEffect5.

		                            names4.SetVector3()
		                            System.Collections.Generic.List`1<System.String> names5 = data.Names
		                            UnityEngine.VFX.VisualEffect visualEffect6 = visualEffects[local5]

		                            [instruction error - managed method being called is null]

		                            [instruction error - managed method being called is null]

		                            visualEffect6.SetVector4()
		                            System.Collections.Generic.List`1<System.String> names6 = data.Names
		                            UnityEngine.VFX.VisualEffect visualEffect7 = visualEffects[local5]

		                            [instruction error - managed method being called is null]

		                            visualEffect7.SetInt()
		                            System.Collections.Generic.List`1<System.String> names7 = data.Names
		                            UnityEngine.VFX.VisualEffect visualEffect8 = visualEffects[local5]

		                            [instruction error - managed method being called is null]

		                            visualEffect8.SetBool()
		                            System.Collections.Generic.List`1<ProjectM.Presentation.ProxyVFXGradient> gradients = data.Gradients

		                            [instruction error - managed method being called is null]
		                            ulong local63 = 0

		                            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                            System.Int32 0 = 0
		                              = local63.
		                            System.Collections.Generic.List`1<System.String> names8 = data.Names
		                            UnityEngine.VFX.VisualEffect visualEffect9 = visualEffects[local5]

		                            UnityEngine.Gradient gradient = visualEffect9.GetGradient()

		                            gradient.set_colorKeys()

		                            gradient.set_alphaKeys()

		                            gradient.set_mode()
		                            System.Collections.Generic.List`1<System.String> names9 = data.Names
		                            UnityEngine.VFX.VisualEffect visualEffect10 = visualEffects[local5]

		                            visualEffect10.SetGradient()
		                            System.Collections.Generic.List`1<System.String> names10 = data.Names
		                            UnityEngine.VFX.VisualEffect visualEffect11 = visualEffects[local5]

		                            [instruction error - managed method being called is null]

		                            visualEffect11.SetTexture()
		                            System.Collections.Generic.List`1<System.String> names11 = data.Names
		                            UnityEngine.VFX.VisualEffect visualEffect12 = visualEffects[local5]

		                            [instruction error - managed method being called is null]

		                            visualEffect12.SetAnimationCurve()

		                            INSN_18483380C:
		                            local25 += 1

		                            ProjectM.Presentation.ProxyVFXParticleSystemBlobAsset item6 = value.Item
		                        endif
                                
		                        local5 += 1
		                    endif
                            
		                    return
		                    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyVFXPrefab
	System.Void .ctor()
		System.Collections.Generic.List`1<UnityEngine.Texture> list = new System.Collections.Generic.List`1<UnityEngine.Texture>()

		list..ctor()
		this.Textures = list
		System.Collections.Generic.List`1<UnityEngine.AnimationCurve> list2 = new System.Collections.Generic.List`1<UnityEngine.AnimationCurve>()

		list2..ctor()
		this.Curves = list2
		System.Collections.Generic.List`1<ProjectM.Presentation.ProxyVFXGradient> list3 = new System.Collections.Generic.List`1<ProjectM.Presentation.ProxyVFXGradient>()

		list3..ctor()
		this.Gradients = list3
		System.Collections.Generic.List`1<System.String> list4 = new System.Collections.Generic.List`1<System.String>()

		list4..ctor()
		this.Names = list4

		base..ctor()
		return


