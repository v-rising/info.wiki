Type: StaticHierarchyConversion


	Generated Pseudocode:

	Declaring Type: ProjectM.StaticHierarchyConversion
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		Unity.Entities.EntityQueryBuilder entityQueryBuilder = .WithNone<ProjectM.DynamicHierarchyAuthoring, ProjectM.RagdollDriverComponent, ProjectM.Physics.PhysicsRubbleAuthoring>()
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		System.Int32 112 = 112
		  = entityQueryBuilder.
		  = entityQueryBuilder.

		..ctor(this, {'<OnUpdate>b__0_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.PrefabGuidComponent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticHierarchyConversion
	System.Void CreateStaticHierarchy(UnityEngine.Transform rootTransform)
		ulong local3 = 0
		ulong local4 = 0

		UnityEngine.Transform parent = rootTransform.parent
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, local8) //(Object x, Object y)

		if (boolean == False)

		    System.Int32 childCount = .childCount

		    if (childCount != 0)

		        Unity.Entities.Entity primaryEntity = base.GetPrimaryEntity()

		        UnityEngine.Transform[] componentsInChildren = .GetComponentsInChildren<UnityEngine.Transform>(True) //(Boolean includeInactive)

		        ..ctor(3) //(Allocator allocator)

		        if (local4 < componentsInChildren.Length)
		            UnityEngine.Transform transform = componentsInChildren[local4]

		            Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		              = entities.
		              = entities.

		            System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		            if (iEnumerator == 0)
                        goto INSN_182C0A0C9
                    endif

		            [instruction error - managed method being called is null]

		            if (iEnumerator == 0)
		            endwhile
                    
		            goto INSN_182C0A509
                    

		            Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		            System.Boolean boolean2 = .HasComponent<ProjectM.DestroyedDuringConversion>()

		            if (boolean2 == False)

		                Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager

		                System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Translation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		                System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Rotation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)

		                System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Scale' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)

		                System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'NonUniformScale' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)

		                System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'LocalToParent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		                ulong local49 = 0

		                ..ctor(componentType, componentType2, componentType3, componentType4, componentType5) //(ComponentType a, ComponentType b, ComponentType c, ComponentType d, ComponentType e)

		                .RemoveComponent()

		                Unity.Entities.EntityManager dstEntityManager3 = .DstEntityManager

		                System.Boolean boolean3 = .HasComponent<Unity.Transforms.Parent>()

		                if (boolean3 != False)

		                    UnityEngine.Matrix4x4 worldToLocalMatrix = .worldToLocalMatrix
		                    System.Single single = worldToLocalMatrix.m01
		                    System.Single single2 = worldToLocalMatrix.m02
		                    System.Single single3 = worldToLocalMatrix.m03

		                    UnityEngine.Matrix4x4 localToWorldMatrix = .localToWorldMatrix
		                    System.Single single4 = localToWorldMatrix.m01
		                    System.Single single5 = localToWorldMatrix.m02
		                    System.Single single6 = localToWorldMatrix.m03

		                    UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.op_Multiply()
		                    System.Single single7 = matrix4x4.m01
		                    System.Single single8 = matrix4x4.m02
		                    System.Single single9 = matrix4x4.m03

		                    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit(local49) //(Matrix4x4 m)
		                    Unity.Mathematics.float4 float4 = float4x4.c1
		                    Unity.Mathematics.float4 float42 = float4x4.c2
		                    Unity.Mathematics.float4 float43 = float4x4.c3
		                    ulong local77 = 0

		                    ..ctor()

		                    .Add(local77) //(T& value)

		                    Unity.Entities.EntityManager dstEntityManager4 = .DstEntityManager

		                    .SetComponentData<Unity.Transforms.Parent>()

		                    INSN_182C0A0C9:
		                    local4 += 1

		                    if (iEnumerator == 0)
                                goto INSN_182C0A155
                            endif

		                    INSN_182C0A155:

		                    if (local4 != 0)
                                goto INSN_182C0A50F
                            endif

		                    if (local4 == 0)
                                goto INSN_182C0A17E
                            endif
		                    System.Int32 -1 = 4294967295

		                    INSN_182C0A17E:
		                    local4 += 1
		                endif
                        

		                System.Int32 length = .Length

		                if (length == 0)
                            goto INSN_182C0A4AC
                        endif

		                System.Int32 length2 = .Length
		                ulong local87 = 0
		                System.Int32 3 = 3

		                ..ctor()

		                ProjectM.StaticHierarchyBlobAsset staticHierarchyBlobAsset = .ConstructRoot<ProjectM.StaticHierarchyBlobAsset>()

		                System.Int32 length3 = .Length

		                Unity.Entities.BlobBuilderArray`1<Unity.Mathematics.float4x4> blobBuilderArray = .Allocate<Unity.Mathematics.float4x4>()

		                Unity.Entities.EntityManager dstEntityManager5 = base.DstEntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.StaticHierarchyBuffer> dynamicBuffer = .AddBuffer<ProjectM.StaticHierarchyBuffer>()
		                ulong local98 = 0

		                System.Int32 length4 = .Length

		                if (local98 >= length4)
                            goto INSN_182C0A417
                        endif

		                T item = .Item

		                System.Int32 int32 = .Add()

		                Unity.Mathematics.float4x4 item2 = .Item

		                T item3 = .Item
		                  = .
		                  = .
		                  = .
		                item2.c0 = 0
		                item2.c1 = 0
		                item2.c2 = 0
		                item2.c3 = local107
		                local98 += 1

		                INSN_182C0A417:

		                Unity.Entities.BlobAssetReference`1<ProjectM.StaticHierarchyBlobAsset> blobAssetReference = .CreateBlobAssetReference<ProjectM.StaticHierarchyBlobAsset>(4) //(Allocator allocator)

		                Unity.Entities.EntityManager dstEntityManager6 = base.DstEntityManager

		                System.Boolean boolean4 = .AddComponentData<ProjectM.StaticHierarchyData>()
		                local4 += 1

		                .Dispose()

		                if (local4 != 0)
                            goto INSN_182C0A519
                        endif

		                if (local4 == 0)
                            goto INSN_182C0A4AA
                        endif
		                System.Int32 -1 = 4294967295

		                if ( != 668)
                            goto INSN_182C0A4AA
                        endif

		                INSN_182C0A4AA:

		                INSN_182C0A4AC:

		                .Dispose()

		                if (local4 != 0)
                            goto INSN_182C0A60A
                        endif
		            endif
                    
		            return
		            throw new System.IndexOutOfRangeException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_182C0A509:
		            throw new System.NullReferenceException()

		            INSN_182C0A50F:

		            INSN_182C0A519:
		            throw new System.NullReferenceException()

		            System.String name = parent.name
		            throw new System.NullReferenceException()

		            System.String string = System.String.Format()
		            System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		            argumentOutOfRangeException..ctor(string) //(String paramName)
		            throw new System.NullReferenceException()

		            INSN_182C0A60A:



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticHierarchyConversion
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticHierarchyConversion
	System.Void <OnUpdate>b__0_0(ProjectM.PrefabGuidComponent staticHierarchy)

		UnityEngine.Transform transform = staticHierarchy.transform

		UnityEngine.Transform parent = transform.parent
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, local7) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Transform transform2 = staticHierarchy.transform

		    this.CreateStaticHierarchy(transform2) //(Transform rootTransform)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticHierarchyConversion
	System.Void OnCreateForCompiler()

		base..ctor()
		return


