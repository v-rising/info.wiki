Type: RotateAroundAxisConversion


	Generated Pseudocode:

	Declaring Type: ProjectM.RotateAroundAxisConversion
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__0_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.RotateAroundAxisAuthoring>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateAroundAxisConversion
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateAroundAxisConversion
	System.Void <OnUpdate>b__0_0(ProjectM.RotateAroundAxisAuthoring rotateAroundAxisAuthoring)
		ulong local3 = 0
		ulong local4 = 0
		System.Single curveDuration = rotateAroundAxisAuthoring.CurveDuration
		ProjectM.Axis axis = rotateAroundAxisAuthoring.Axis
		System.Int32 7 = 7

		if (rotateAroundAxisAuthoring == 0)
		    ulong local7 = 0

		    Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		      = entities.
		      = entities.

		    System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		    if (iEnumerator == 0)
                goto INSN_184A0D18C
            endif

		    if (local4 < local14)
		        local4 += local4

		        if (local4 == local14)
                    goto INSN_184A0D172
                endif
		        local4 += 1
		    endif
            
		      = iEnumerator.

		    Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		    System.Boolean boolean = .HasComponent<Unity.Transforms.LocalToWorld>()

		    if (boolean != False)
		    endwhile
            
		    goto INSN_184A0D1D5
            

		    Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager

		    if (boolean != False)
                goto INSN_184A0D0F0
            endif

		    System.Boolean boolean2 = .AddComponentData<ProjectM.RotateAroundAxis>()

		    INSN_184A0D172:
		    iEnumerator += iEnumerator
		    boolean2 += constant21

		    INSN_184A0D18C:

		    if (iEnumerator == 0)
                goto INSN_184A0D1BC
            endif

		    INSN_184A0D1BC:

		    if (local23 != 0)
                goto INSN_184A0D1DB
            endif
		    return

		    INSN_184A0D1D5:
		    throw new System.NullReferenceException()

		    INSN_184A0D1DB:



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateAroundAxisConversion
	System.Void OnCreateForCompiler()

		base..ctor()
		return


