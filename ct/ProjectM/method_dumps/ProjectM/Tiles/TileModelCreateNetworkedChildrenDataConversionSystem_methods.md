Type: TileModelCreateNetworkedChildrenDataConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelCreateNetworkedChildrenDataConversionSystem
	System.Void OnUpdate()

		if (constant1 == 0)
		endif
        
		ProjectM.Tiles.TileModelCreateNetworkedChildrenDataConversionSystem/<>c__DisplayClass0_0 enumeratorInstance = new ProjectM.Tiles.TileModelCreateNetworkedChildrenDataConversionSystem/<>c__DisplayClass0_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		System.Collections.Generic.List`1<ProjectM.Network.NetworkedComponent> list = new System.Collections.Generic.List`1<ProjectM.Network.NetworkedComponent>()

		list..ctor()
		enumeratorInstance.networkedChildren = list

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Tiles.TileModelComponent, ProjectM.Network.NetworkedComponent, ProjectM.PrefabGuidComponent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelCreateNetworkedChildrenDataConversionSystem
	System.Void GetEntitiesRecursively(UnityEngine.Transform transform, System.Collections.Generic.List`1<Unity.Entities.Entity> result)
		ulong local4 = 0

		Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		  = entities.
		  = entities.

		result.AddRange(entities) //(IEnumerable`1 collection)

		System.Collections.IEnumerator enumerator = transform.GetEnumerator()

		if (enumerator != 0)

		    if (local4 < local12)
		        local4 += local4
		        local4 += 1
		    endif
            
		      = local4.

		    if (local4 != 0)
                goto INSN_182C3412C
            endif
		    local4 += local4
		    local4 += 328
		    local4 += constant19

		    INSN_182C3412C:
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local15 = 0

		    if (local4 == 0)
                goto INSN_182C341D5
            endif

		    this.GetEntitiesRecursively(local4, result) //(Transform transform, List`1 result)
		endwhile
        
		goto INSN_182C341E0
        

		if (local4 == 0)
            goto INSN_182C341BC
        endif

		INSN_182C341BC:

		if (local17 != 0)
            goto INSN_182C341E6
        endif
		return

		INSN_182C341D5:

		INSN_182C341E0:
		throw new System.NullReferenceException()

		INSN_182C341E6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelCreateNetworkedChildrenDataConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelCreateNetworkedChildrenDataConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


