```
FPhysicsInterface_PhysX::AddGeometry
physx::PxShape* __cdecl <lambda_1f60bdbe48da0873964b993167dd377e>::operator()(physx::PxGeometry& PGeom, physx::PxTransform& PLocalPose, const float ContactOffset, const float RestOffset, FPhysxUserData* ShapeElemUserData, physx::PxFlags<enum physx::PxShapeFlag::Enum,unsigned char>* PShapeFlags)

48 8B C4 48 89 58 ? 48 89 70 ? 48 89 78 ? 55 41 56 41 57 48 8D 68 ? 48 81 EC B0 00 00 00 4C 8B 31
struct PxGeometryType
{
	enum Enum
	{
		eSPHERE,
		ePLANE,
		eCAPSULE,
		eBOX,
		eCONVEXMESH,
		eTRIANGLEMESH,
		eHEIGHTFIELD,

		eGEOMETRY_COUNT,	//!< internal use only!
		eINVALID = -1		//!< internal use only!
	};
};
    struct NpShape
    {
        char pad_30[0x98];
        uint32_t type;
//PxCapsuleGeometry
        float radius;
        float halfHeight;
    };
NpShape* npShape = (NpShape*)ret;
        LOGD("NpShapetype %d, %f, %f", npShape->type, npShape->radius, npShape->halfHeight);
        if (npShape->type == 2)
        {
            npShape->radius = 88;
            // npShape->halfHeight = 45;
        }

```