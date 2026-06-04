### CBaseHandle
- `0x0000`: **long m_Index** (unsigned)

### CBaseTrace
- `0x0000`: **startpos** (Vector)
- `0x000C`: **endpos** (Vector)
- `0x0018`: **plane** (cplane_t)
- `0x002C`: **fraction** (float)
- `0x0030`: **contents** (int)
- `0x0034`: **short dispFlags** (unsigned)
- `0x0036`: **allsolid** (bool)
- `0x0037`: **startsolid** (bool)

### CEntInfo
- `0x0000`: **m_pEntity** (IHandleEntity*)
- `0x0004`: **m_SerialNumber** (int)
- `0x0008`: **m_pPrev** (CEntInfo*)
- `0x000C`: **m_pNext** (CEntInfo*)

### CGameTrace
- `0x0038`: **fractionleftsolid** (float)
- `0x003C`: **surface** (csurface_t)
- `0x0044`: **hitgroup** (int)
- `0x0048`: **physicsbone** (short)
- `0x004C`: **m_pEnt** (C_BaseEntity*)
- `0x0050`: **hitbox** (int)

### CStudioHdr
- `0x0000`: **m_pStudioHdr** (studiohdr_t*)

### C_BaseCombatCharacter
- `0x2B14`: **m_bFOVChanged** (bool)
- `0x2344`: **m_iAmmo** (int)
- `0x2B00`: **m_iFOV** (int)
- `0x2B04`: **m_iFOVStart** (int)
- `0x2730`: **m_flNextAttack** (float)
- `0x2B08`: **m_flFOVTime** (float)
- `0x4AC8`: **m_hActiveWeapon** (CBaseHandle)

### C_BaseEntity
- `0x04D1`: **m_lifeState** (char)
- `0x0596`: **m_bDormant** (bool)
- `0x04DC`: **m_iTeamNum** (int)
- `0x4F90`: **m_iHealth** (int)
- `0x5028`: **m_nTickBase** (int)
- `0x4FB4`: **m_flMaxspeed** (float)
- `0x4FFC`: **m_flWaterJumpTime** (float)
- `0x4FA4`: **m_flStepSoundTime** (float)
- `0x5004`: **m_flSwimSoundTime** (float)
- `0x5024`: **m_flPhysics** (float)
- `0x0528`: **m_vecViewOffset** (Vector)
- `0x0534`: **m_vecVelocity** (Vector)
- `0x0570`: **m_vecBaseVelocity** (Vector)
- `0x066C`: **m_angRotation** (QAngle)
- `0x076C`: **m_vecOrigin** (Vector)
- `0x4B8C`: **m_vecPunchAngle** (Vector)
- `0x4BD0`: **m_vecPunchAngleVel** (Vector)
- `0x0908`: **m_vecNetworkOrigin** (Vector)
- `0x0914`: **m_angNetworkAngles** (QAngle)
- `0x0880`: **m_rgflCoordinateFrame** (matrix3x4_t)
- `0x1034`: **m_pStudioHdr** (CStudioHdr*)

### ClientClass
- `0x0000`: **m_pCreateFn** (CreateClientClassFn)
- `0x0004`: **m_pCreateEventFn** (CreateEventFn)
- `0x0008`: **char* m_pNetworkName** (const)
- `0x000C`: **m_pRecvTable** (RecvTable*)
- `0x0010`: **m_pNext** (ClientClass*)
- `0x0014`: **m_ClassID** (int)

### Engine/Client Globals
- `0x006E2550`: **key_array (client)** (int*)
- `0x00E0`: **max_user_server_index** (int64)
- `0x00352DF8`: **key_array (engine)** (int*)
- `0x0051816C`: **viewangles** (int*)
- `0x00DC`: **view_stack** (std::uintptr_t)
- `0x006E1970`: **bone_key_array** (int*)
- `0x008137C8`: **GetBasePlayer pointer** (uintptr_t)

### InterfaceReg
- `0x0000`: **m_CreateFn** (InstantiateInterfaceFn)
- `0x0004`: **char* m_pName** (const)
- `0x0008`: **m_pNext** (InterfaceReg*)

### Quaternion
- `0x0000`: **x** (float)
- `0x0004`: **y** (float)
- `0x0008`: **z** (float)
- `0x000C`: **w** (float)

### RadianEuler
- `0x0000`: **x** (float)
- `0x0004`: **y** (float)
- `0x0008`: **z** (float)

### Ray_t
- `0x0000`: **m_Start** (Vector)
- `0x000C`: **m_Delta** (Vector)
- `0x0018`: **m_StartOffset** (Vector)
- `0x0024`: **m_Extents** (Vector)
- `0x0030`: **m_IsRay** (bool)
- `0x0034`: **m_IsSwept** (bool)

### VMatrix
- `0x0000`: **m** (float)

### Vector
- `0x0000`: **x** (float)
- `0x0004`: **y** (float)
- `0x0008`: **z** (float)

### Vector2D
- `0x0000`: **x** (float)
- `0x0004`: **y** (float)

### Vector4D
- `0x0000`: **x** (float)
- `0x0004`: **y** (float)
- `0x0008`: **z** (float)
- `0x000C`: **w** (float)

### VectorAligned
- `0x000C`: **w** (float)

### cplane_t
- `0x0000`: **normal** (Vector)
- `0x000C`: **dist** (float)
- `0x0010`: **type** (byte)
- `0x0011`: **signbits** (byte)
- `0x0012`: **pad** (byte)

### csurface_t
- `0x0000`: **char* name** (const)
- `0x0004`: **surfaceProps** (short)
- `0x0006`: **short flags** (unsigned)

### matrix3x4_t
- `0x0000`: **m_flMatVal** (float)

### mstudiobbox_t
- `0x0000`: **bone** (int)
- `0x0004`: **group** (int)
- `0x0008`: **bbmin** (Vector)
- `0x0014`: **bbmax** (Vector)
- `0x0020`: **szhitboxnameindex** (int)
- `0x0024`: **unused** (int)

### mstudiobone_t
- `0x0000`: **sznameindex** (int)
- `0x0004`: **parent** (int)
- `0x0008`: **bonecontroller** (int)
- `0x0020`: **pos** (Vector)
- `0x002C`: **quat** (Quaternion)
- `0x003C`: **rot** (RadianEuler)
- `0x0048`: **posscale** (Vector)
- `0x0054`: **rotscale** (Vector)
- `0x0060`: **poseToBone** (matrix3x4_t)
- `0x0090`: **qAlignment** (Quaternion)
- `0x00A0`: **flags** (int)
- `0x00A4`: **proctype** (int)
- `0x00A8`: **procindex** (int)
- `0x00AC`: **physicsbone** (int)
- `0x00B0`: **surfacepropidx** (int)
- `0x00B4`: **contents** (int)
- `0x00BC`: **unused** (int)

### mstudiohitboxset_t
- `0x0000`: **sznameindex** (int)
- `0x0004`: **numhitboxes** (int)
- `0x0008`: **hitboxindex** (int)

### player_info_t
- `0x0000`: **name** (char)
- `0x0020`: **userID** (int)
- `0x0024`: **guid** (char)
- `0x0048`: **int friendsID** (unsigned)
- `0x004C`: **friendsName** (char)
- `0x006C`: **fakeplayer** (bool)
- `0x006D`: **ishltv** (bool)
- `0x0070`: **long customFiles** (unsigned)
- `0x0080`: **char filesDownloaded** (unsigned)

### studiohdr_t
- `0x0000`: **id** (int)
- `0x0004`: **version** (int)
- `0x0008`: **checksum** (long)
- `0x000C`: **name** (char)
- `0x004C`: **length** (int)
- `0x0050`: **eyeposition** (Vector)
- `0x005C`: **illumposition** (Vector)
- `0x0068`: **hull_min** (Vector)
- `0x0074`: **hull_max** (Vector)
- `0x0080`: **view_bbmin** (Vector)
- `0x008C`: **view_bbmax** (Vector)
- `0x0098`: **flags** (int)
- `0x009C`: **numbones** (int)
- `0x00A0`: **boneindex** (int)
- `0x00A4`: **numbonecontrollers** (int)
- `0x00A8`: **bonecontrollerindex** (int)
- `0x00AC`: **numhitboxsets** (int)
- `0x00B0`: **hitboxsetindex** (int)
- `0x00B4`: **numlocalanim** (int)
- `0x00B8`: **localanimindex** (int)
- `0x00BC`: **numlocalseq** (int)
- `0x00C0`: **localseqindex** (int)
- `0x00C4`: **activitylistversion** (int)
- `0x00C8`: **eventsindexed** (int)
- `0x00CC`: **numtextures** (int)
- `0x00D0`: **textureindex** (int)
- `0x00D4`: **numcdtextures** (int)
- `0x00D8`: **cdtextureindex** (int)
- `0x00DC`: **numskinref** (int)
- `0x00E0`: **numskinfamilies** (int)
- `0x00E4`: **skinindex** (int)
- `0x00E8`: **numbodyparts** (int)
- `0x00EC`: **bodypartindex** (int)
- `0x00F0`: **numlocalattachments** (int)
- `0x00F4`: **localattachmentindex** (int)
- `0x00F8`: **numlocalnodes** (int)
- `0x00FC`: **localnodeindex** (int)
- `0x0100`: **localnodenameindex** (int)
- `0x0104`: **numflexdesc** (int)
- `0x0108`: **flexdescindex** (int)
- `0x010C`: **numflexcontrollers** (int)
- `0x0110`: **flexcontrollerindex** (int)
- `0x0114`: **numflexrules** (int)
- `0x0118`: **flexruleindex** (int)
- `0x011C`: **numikchains** (int)
- `0x0120`: **ikchainindex** (int)
- `0x0124`: **nummouths** (int)
- `0x0128`: **mouthindex** (int)
- `0x012C`: **numlocalposeparameters** (int)
- `0x0130`: **localposeparamindex** (int)
- `0x0134`: **surfacepropindex** (int)
- `0x0138`: **keyvalueindex** (int)
- `0x013C`: **keyvaluesize** (int)
- `0x0140`: **numlocalikautoplaylocks** (int)
- `0x0144`: **localikautoplaylockindex** (int)
- `0x0148`: **mass** (float)
- `0x014C`: **contents** (int)
- `0x0150`: **numincludemodels** (int)
- `0x0154`: **includemodelindex** (int)
- `0x0158`: **virtualModel** (void*)
- `0x015C`: **szanimblocknameindex** (int)
- `0x0160`: **numanimblocks** (int)
- `0x0164`: **animblockindex** (int)
- `0x0168`: **animblockModel** (void*)
- `0x016C`: **bonetablebynameindex** (int)
- `0x0170`: **pVertexBase** (void*)
- `0x0174`: **pIndexBase** (void*)
- `0x0178`: **constdirectionallightdot** (byte)
- `0x0179`: **rootLOD** (byte)
- `0x017A`: **unused** (byte)
- `0x017C`: **zeroframecacheindex** (int)
- `0x0180`: **unused2** (int)
