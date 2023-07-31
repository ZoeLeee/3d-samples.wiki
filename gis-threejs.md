```
#version 300 es
#define attribute in
#define varying out
#define texture2D texture
precision highp float;
precision highp int;
#define HIGH_PRECISION
#define SHADER_NAME ShaderMaterial
#define VERTEX_TEXTURES
#define GAMMA_FACTOR 1.5
#define MAX_BONES 0
#define USE_FOG
#define FOG_EXP2
#define BONE_TEXTURE
#define USE_SHADOWMAP
#define SHADOWMAP_TYPE_PCF_SOFT
uniform mat4 modelMatrix;
uniform mat4 modelViewMatrix;
uniform mat4 projectionMatrix;
uniform mat4 viewMatrix;
uniform mat3 normalMatrix;
uniform vec3 cameraPosition;
uniform bool isOrthographic;
#ifdef USE_INSTANCING
    attribute mat4 instanceMatrix;
#endif
#ifdef USE_INSTANCING_COLOR
    attribute vec3 instanceColor;
#endif
#ifdef INSTANCED
    attribute vec3 instancePosition;
    attribute vec4 instanceQuaternion;
    attribute vec3 instanceScale;
    attribute vec3 instanceColor;
    mat4 compose(vec3 position, vec4 quaternion, vec3 scale) {
        float x = quaternion.x, y = quaternion.y, z = quaternion.z, w = quaternion.w;
        float x2 = x + x, y2 = y + y, z2 = z + z;
        float xx = x * x2, xy = x * y2, xz = x * z2;
        float yy = y * y2, yz = y * z2, zz = z * z2;
        float wx = w * x2, wy = w * y2, wz = w * z2;
        float sx = scale.x, sy = scale.y, sz = scale.z;
        return mat4(( 1. - ( yy + zz ) ) * sx, ( xy + wz ) * sx, ( xz - wy ) * sx, 0., ( xy - wz ) * sy, ( 1. - ( xx + zz ) ) * sy, ( yz + wx ) * sy, 0., ( xz + wy ) * sz, ( yz - wx ) * sz, ( 1. - ( xx + yy ) ) * sz, 0., position.x, position.y, position.z, 1.
        );
    }
#endif
attribute vec3 position;
attribute vec3 normal;
attribute vec2 uv;
#ifdef USE_TANGENT
    attribute vec4 tangent;
#endif
#ifdef USE_COLOR
    attribute vec3 color;
#endif
#ifdef USE_MORPHTARGETS
    attribute vec3 morphTarget0;
    attribute vec3 morphTarget1;
    attribute vec3 morphTarget2;
    attribute vec3 morphTarget3;
    #ifdef USE_MORPHNORMALS
        attribute vec3 morphNormal0;
        attribute vec3 morphNormal1;
        attribute vec3 morphNormal2;
        attribute vec3 morphNormal3;
    #else
        attribute vec3 morphTarget4;
        attribute vec3 morphTarget5;
        attribute vec3 morphTarget6;
        attribute vec3 morphTarget7;
    #endif
#endif
#ifdef USE_SKINNING
    attribute vec4 skinIndex;
    attribute vec4 skinWeight;
#endif

//顶点稍后再说
precision highp float;
varying vec2 texCoords;
varying vec3 PositionWS;
//varying vec3 ModelPostion;

varying float v_distance;
varying vec3 v_fogRayleighColor;
varying vec3 v_fogMieColor;
uniform vec4 objectPos;
#ifdef USE_SHADOWMAP
    
    #if 1 > 0
        
        uniform mat4 directionalShadowMatrix[ 1 ];
        varying vec4 vDirectionalShadowCoord[ 1 ];
        struct DirectionalLightShadow {
            float shadowBias;
            float shadowNormalBias;
            float shadowRadius;
            vec2 shadowMapSize;
        };
        uniform DirectionalLightShadow directionalLightShadows[ 1 ];
    #endif
    
    #if 0 > 0
        
        uniform mat4 spotShadowMatrix[ 0 ];
        varying vec4 vSpotShadowCoord[ 0 ];
        struct SpotLightShadow {
            float shadowBias;
            float shadowNormalBias;
            float shadowRadius;
            vec2 shadowMapSize;
        };
        uniform SpotLightShadow spotLightShadows[ 0 ];
    #endif
    
    #if 0 > 0
        
        uniform mat4 pointShadowMatrix[ 0 ];
        varying vec4 vPointShadowCoord[ 0 ];
        struct PointLightShadow {
            float shadowBias;
            float shadowNormalBias;
            float shadowRadius;
            vec2 shadowMapSize;
            float shadowCameraNear;
            float shadowCameraFar;
        };
        uniform PointLightShadow pointLightShadows[ 0 ];
    #endif
    
    /*
    #if 0 > 0
        
        // TODO (abelnation): uniforms for area light shadows
        
    #endif
    */
    
#endif


#ifdef USE_FOG
    
    varying float fogDepth;
#endif


#ifdef USE_LOGDEPTHBUF
    
    #ifdef USE_LOGDEPTHBUF_EXT
        
        uniform float logDepthCameraNear; // @THREE-Modification modify log depth encoding
        
        varying float vFragDepth;
        varying float vIsPerspective;
    #else
        
        uniform float logDepthBufFC;
        uniform float logDepthCameraNear; // @THREE-Modification modify log depth encoding
        
        
    #endif
    
#endif

#ifdef QUANTIZATION_BITS12
    uniform mat4 u_scaleAndBias;
#endif

#define PI 3.141592653589793
#define PI2 6.283185307179586
#define PI_HALF 1.5707963267948966
#define RECIPROCAL_PI 0.3183098861837907
#define RECIPROCAL_PI2 0.15915494309189535
#define EPSILON 1e-6

#ifndef saturate
    // <tonemapping_pars_fragment> may have defined saturate() already
    #define saturate(a) clamp( a, 0.0, 1.0 )
#endif
#define whiteComplement(a) ( 1.0 - saturate( a ) )

float pow2( const in float x ) {
    return x*x;
}
float pow3( const in float x ) {
    return x*x*x;
}
float pow4( const in float x ) {
    float x2 = x*x;
    return x2*x2;
}
float average( const in vec3 color ) {
    return dot( color, vec3( 0.3333 ) );
}
// expects values in the range of [0, 1]x[0, 1], returns values in the [0, 1] range.
// do not collapse into a single function per: http://byteblacksmith.com/improvements-to-the-canonical-one-liner-glsl-rand-for-opengl-es-2-0/
highp float rand( const in vec2 uv ) {
    const highp float a = 12.9898, b = 78.233, c = 43758.5453;
    highp float dt = dot( uv.xy, vec2( a, b ) ), sn = mod( dt, PI );
    return fract(sin(sn) * c);
}
#ifdef HIGH_PRECISION
    float precisionSafeLength( vec3 v ) {
        return length( v );
    }
#else
    float max3( vec3 v ) {
        return max( max( v.x, v.y ), v.z );
    }
    float precisionSafeLength( vec3 v ) {
        float maxComponent = max3( abs( v ) );
        return length( v / maxComponent ) * maxComponent;
    }
#endif

struct IncidentLight {
    vec3 color;
    vec3 direction;
    bool visible;
};
struct ReflectedLight {
    vec3 directDiffuse;
    vec3 directSpecular;
    vec3 indirectDiffuse;
    vec3 indirectSpecular;
};
struct GeometricContext {
    vec3 position;
    vec3 normal;
    vec3 viewDir;
    #ifdef CLEARCOAT
        vec3 clearcoatNormal;
    #endif
};
vec3 transformDirection( in vec3 dir, in mat4 matrix ) {
    return normalize( ( matrix * vec4( dir, 0.0 ) ).xyz );
}
vec3 inverseTransformDirection( in vec3 dir, in mat4 matrix ) {
    // dir can be either a direction vector or a normal vector
    // upper-left 3x3 of matrix is assumed to be orthogonal
    
    return normalize( ( vec4( dir, 0.0 ) * matrix ).xyz );
}
vec3 projectOnPlane(in vec3 point, in vec3 pointOnPlane, in vec3 planeNormal ) {
    float distance = dot( planeNormal, point - pointOnPlane );
    return - distance * planeNormal + point;
}
float sideOfPlane( in vec3 point, in vec3 pointOnPlane, in vec3 planeNormal ) {
    return sign( dot( point - pointOnPlane, planeNormal ) );
}
vec3 linePlaneIntersect( in vec3 pointOnLine, in vec3 lineDirection, in vec3 pointOnPlane, in vec3 planeNormal ) {
    return lineDirection * ( dot( planeNormal, pointOnPlane - pointOnLine ) / dot( planeNormal, lineDirection ) ) + pointOnLine;
}
mat3 transposeMat3( const in mat3 m ) {
    mat3 tmp;
    tmp[ 0 ] = vec3( m[ 0 ].x, m[ 1 ].x, m[ 2 ].x );
    tmp[ 1 ] = vec3( m[ 0 ].y, m[ 1 ].y, m[ 2 ].y );
    tmp[ 2 ] = vec3( m[ 0 ].z, m[ 1 ].z, m[ 2 ].z );
    return tmp;
}
// https://en.wikipedia.org/wiki/Relative_luminance
float linearToRelativeLuminance( const in vec3 color ) {
    vec3 weights = vec3( 0.2126, 0.7152, 0.0722 );
    return dot( weights, color.rgb );
}
// @THREE-Modification Cartesian3 to webgl
vec3 czm_converPosition( vec3 origin ) {
    vec3 res = vec3( 0.0 );
    res.x = -origin.x;
    res.y = origin.z;
    res.z = origin.y;
    return res;
}
// @THREE-Modification vector applyQuaternion
vec3 applyQuaternion ( vec3 v, vec4 q ) {
    float ix = q.w * v.x + q.y * v.z - q.z * v.y;
    float iy = q.w * v.y + q.z * v.x - q.x * v.z;
    float iz = q.w * v.z + q.x * v.y - q.y * v.x;
    float iw = - q.x * v.x - q.y * v.y - q.z * v.z;
    return vec3( ix * q.w + iw * ( -q.x ) + iy * ( -q.z ) - iz * ( -q.y ), iy * q.w + iw * ( -q.y ) + iz * ( -q.x ) - ix * ( -q.z ), iz * q.w + iw * ( -q.z ) + ix * ( -q.y ) - iy * ( -q.x ) );
}
bool isPerspectiveMatrix( mat4 m ) {
    return m[ 2 ][ 3 ] == - 1.0;
}
vec2 equirectUv( in vec3 dir ) {
    // dir is assumed to be unit length
    
    float u = atan( dir.z, dir.x ) * RECIPROCAL_PI2 + 0.5;
    float v = asin( clamp( dir.y, - 1.0, 1.0 ) ) * RECIPROCAL_PI + 0.5;
    return vec2( u, v );
}
// attribute float normalB;
// 是否开启地形
// uniform float isEnableTerrain;
// 太阳光方向
uniform vec3 sunDirection;
// 法线与方向光点积

varying float dotValue;
varying vec3 sunDirectionEC;
varying vec3 normalEC;
struct AtmosphereColor {
    vec3 mie;
    vec3 rayleigh;
};

//之前的逻辑有问题，大尺度下需要时刻思考精度问题

vec3 czm_decodePos(vec3 encoded, mat4 fromScaledENU, vec4 pos) {
    float temp = encoded.x / 4096.0;
    float temp_x = floor(temp) /4096.0;
    float temp_y = temp - floor(temp);
    float temp_z = encoded.y / 4096.0;
    temp_z = floor(temp_z) / 4096.0;
    vec4 temp_result = vec4(temp_x, temp_y, temp_z, 1.0);
    vec4 o_pos = fromScaledENU*temp_result;
    vec3 final = o_pos.xyz;
    return final;
}
vec2 czm_decodeUv(vec3 encoded) {
    float tempuv = encoded.z / 4096.0;
    float  u = floor(tempuv) / 4096.0;
    float  v = tempuv - floor(tempuv);
    return vec2(u, v);
}
float czm_signNotZero(float value) {
    return value >= 0.0 ? 1.0 : -1.0;
}
vec2 czm_signNotZero(vec2 value) {
    return vec2(czm_signNotZero(value.x), czm_signNotZero(value.y));
}
/**
* Decodes a unit-length vector in 'oct' encoding to a normalized 3-component Cartesian vector.
* The 'oct' encoding is described in "A Survey of Efficient Representations of Independent Unit Vectors", * Cigolle et al 2014: http://jcgt.org/published/0003/02/01/
*
* @name czm_octDecode
* @param {vec2} encoded The oct-encoded, unit-length vector
* @param {float} range The maximum value of the SNORM range. The encoded vector is stored in log2(rangeMax+1) bits.
* @returns {vec3} The decoded and normalized vector
*/
vec3 czm_octDecode(vec2 encoded, float range) {
    if (encoded.x == 0.0 && encoded.y == 0.0) {
        return vec3(0.0, 0.0, 0.0);
    }
    encoded = encoded / range * 2.0 - 1.0;
    vec3 v = vec3(encoded.x, encoded.y, 1.0 - abs(encoded.x) - abs(encoded.y));
    if (v.z < 0.0) {
        v.xy = (1.0 - abs(v.yx)) * czm_signNotZero(v.xy);
    }
    return normalize(v);
}
/**
* Decodes a unit-length vector in 'oct' encoding to a normalized 3-component Cartesian vector.
* The 'oct' encoding is described in "A Survey of Efficient Representations of Independent Unit Vectors", * Cigolle et al 2014: http://jcgt.org/published/0003/02/01/
*
* @name czm_octDecode
* @param {vec2} encoded The oct-encoded, unit-length vector
* @returns {vec3} The decoded and normalized vector
*/
vec3 czm_octDecode(vec2 encoded) {
    return czm_octDecode(encoded, 255.0);
}
/**
* Decodes a unit-length vector in 'oct' encoding packed into a floating-point number to a normalized 3-component Cartesian vector.
* The 'oct' encoding is described in "A Survey of Efficient Representations of Independent Unit Vectors", * Cigolle et al 2014: http://jcgt.org/published/0003/02/01/
*
* @name czm_octDecode
* @param {float} encoded The oct-encoded, unit-length vector
* @returns {vec3} The decoded and normalized vector
*/
vec3 czm_octDecode(float encoded) {
    float temp = encoded / 256.0;
    float x = floor(temp);
    float y = (temp - x) * 256.0;
    return czm_octDecode(vec2(x, y));
}
uniform	vec3 v3LightPosInput;
uniform	float fInnerRadius;
uniform	float fOuterRadius;
uniform	float Km;
uniform	float Kr;
uniform	float ESun;
uniform float fScaleDepth;
uniform int nSamples;
uniform float fSamples;

//搞定

// Returns the near intersection point of a line and a sphere
float getNearIntersection(vec3 v3Pos, vec3 v3Ray, float fDistance2, float fRadius2) {
    float B = 2.0 * dot(v3Pos, v3Ray);
    float C = fDistance2 - fRadius2;
    float fDet = max(0.0, B*B - 4.0 * C);
    return 0.5 * (-B - sqrt(fDet));
}
//搞定
float scale(float fCos, float fScaleDepth) {
    float x = 1.0 - fCos;
    return fScaleDepth * exp(-0.00287 + x*(0.459 + x*(3.83 + x*(-6.80 + x*5.25))));
}
AtmosphereColor computeGroundAtmosphereFromSpace(vec3 v3Pos, bool useSunLighting) {
    vec3 v3InvWavelength = vec3(1.0 / pow(0.650, 4.0), 1.0 / pow(0.570, 4.0), 1.0 / pow(0.475, 4.0));
    vec3 v3CameraPos = vec3(0.0, 0.0, 0.0);
    v3CameraPos = cameraPosition;
    
    // vec3 v3LightPos = v3LightPosInput / length(v3LightPosInput);
    
    vec3 v3LightPos = v3LightPosInput;
    float fCameraHeight = length(v3CameraPos);
    float fCameraHeight2 = fCameraHeight * fCameraHeight;
    float inOutFactor = 1.05;
    float fInnerRadius2 = fInnerRadius * fInnerRadius;
    float fOuterRadius2 = fOuterRadius * fOuterRadius;
    float fKrESun = Kr * ESun;
    float fKmESun = Km * ESun;
    float fKr4PI = Kr * 4.0 * PI;
    float fKm4PI = Km * 4.0 * PI;
    float fInvScaleDepth = 1.0 / fScaleDepth;
    float fScale = 1.0 / (fOuterRadius - fInnerRadius);
    float fScaleOverScaleDepth = fScale / fScaleDepth;
    
    ////////////////////////////////////////////////
    
    // Get the ray from the camera to the vertex and its length (which is the far point of the ray passing through the atmosphere)
    // vec3 v3Pos = PositionWS;
    vec3 v3Ray = v3Pos - v3CameraPos;
    v3Pos = normalize(v3Pos);
    float fFar = length(v3Ray);
    v3Ray /= fFar;
    // Calculate the closest intersection of the ray with the outer atmosphere (which is the near point of the ray passing through the atmosphere)
    
    float fNear = getNearIntersection(v3CameraPos, v3Ray, fCameraHeight2, fOuterRadius2);
    // Calculate the ray's starting position, then calculate its scattering offset
    
    vec3 v3Start = v3CameraPos + v3Ray * fNear;
    fFar -= fNear;
    float fDepth = exp((fInnerRadius - fOuterRadius) * fInvScaleDepth);
    
    
    //changed by zhgu if you donnot want night make it 1.0
    
    float fLightAngle = useSunLighting ? dot(v3LightPos, v3Pos)/length(v3Pos) : 1.0;
    float fCameraAngle = dot(-v3Ray, v3Pos)/length(v3Pos);
    //float fLightAngle = dot(v3LightPos, v3Pos);
    
    float fCameraScale = scale(fCameraAngle, fScaleDepth);
    float fLightScale = scale(fLightAngle, fScaleDepth);
    float fCameraOffset = fDepth*fCameraScale;
    float fTemp = (fLightScale + fCameraScale);
    // Initialize the scattering loop variables
    
    //gl_FrontColor = vec4(0.0, 0.0, 0.0, 0.0);
    float fSampleLength = fFar / fSamples;
    float fScaledLength = fSampleLength * fScale;
    vec3 v3SampleRay = v3Ray * fSampleLength;
    vec3 v3SamplePoint = v3Start + v3SampleRay * 0.5;
    // Now loop through the sample rays
    
    vec3 v3FrontColor = vec3(0.0, 0.0, 0.0);
    vec3 v3Attenuate = vec3(0.0, 0.0, 0.0);
    for(int i = 0; i<2; i++) {
        float fHeight = length(v3SamplePoint);
        float fDepth = exp(fScaleOverScaleDepth * (fInnerRadius - fHeight));
        float fScatter = fDepth*fTemp - fCameraOffset;
        v3Attenuate = exp(-fScatter * (v3InvWavelength * fKr4PI + fKm4PI));
        v3FrontColor += v3Attenuate * (fDepth * fScaledLength);
        v3SamplePoint += v3SampleRay;
    }
    AtmosphereColor color;
    color.mie = v3FrontColor * (v3InvWavelength * fKrESun + fKmESun);
    color.rayleigh = v3Attenuate;
    return color;
}
void main( ) {
    vec3 czm_position = vec3(0.0);
    vec2 textureCoordinates = vec2(0.0);
    #ifdef QUANTIZATION_BITS12
        czm_position = czm_decodePos(position, u_scaleAndBias, objectPos);
        textureCoordinates = czm_decodeUv(position);
        //czm_position = position;
        
    #else
        czm_position = position;
        textureCoordinates = uv;
    #endif
    //czm_position = czm_converPosition(czm_position);
    vec4 worldPosition = modelMatrix * vec4( czm_position, 1.0 );
    PositionWS = czm_position.xyz + objectPos.xyz;
    v_distance = length((modelViewMatrix * vec4(czm_position.xyz, 1.0)).xyz);
    texCoords = textureCoordinates;
    
    // 在顶点着色器里面计算地面大气
    
    AtmosphereColor atmosFogColor = computeGroundAtmosphereFromSpace(worldPosition.xyz, false);
    v_fogMieColor = atmosFogColor.mie;
    v_fogRayleighColor = atmosFogColor.rayleigh;
    vec4 mvPosition = modelViewMatrix * vec4( czm_position, 1.0 );
    vec3 transformedNormal = transformDirection(worldPosition.xyz, viewMatrix);
    #ifdef USE_SHADOWMAP
        
        #if 1 > 0 || 0 > 0 || 0 > 0
            
            // Offsetting the position used for querying occlusion along the world normal can be used to reduce shadow acne.
            vec3 shadowWorldNormal = inverseTransformDirection( transformedNormal, viewMatrix );
            vec4 shadowWorldPosition;
        #endif
        
        #if 1 > 0
            
            
            
            shadowWorldPosition = worldPosition + vec4( shadowWorldNormal * directionalLightShadows[ 0 ].shadowNormalBias, 0 );
            vDirectionalShadowCoord[ 0 ] = directionalShadowMatrix[ 0 ] * shadowWorldPosition;
        #endif
        
        #if 0 > 0
            
            
            
        #endif
        
        #if 0 > 0
            
            
            
        #endif
        
        /*
        #if 0 > 0
            
            // TODO (abelnation): update vAreaShadowCoord with area light info
            
        #endif
        */
        
    #endif
    
    
    #ifdef USE_FOG
        
        fogDepth = - mvPosition.z;
    #endif
    
    
    gl_Position = projectionMatrix * mvPosition;
    #ifdef USE_LOGDEPTHBUF
        
        #ifdef USE_LOGDEPTHBUF_EXT
            
            // @THREE-Modification modify log depth encoding
            vFragDepth = 1.0 + gl_Position.w - logDepthCameraNear;
            vIsPerspective = float( isPerspectiveMatrix( projectionMatrix ) );
        #else
            
            if ( isPerspectiveMatrix( projectionMatrix ) ) {
                // @THREE-Modification modify log depth encoding
                gl_Position.z = log2( max( EPSILON, gl_Position.w - logDepthCameraNear + 1.0 ) ) * logDepthBufFC - 1.0;
                gl_Position.z *= gl_Position.w;
            }
        #endif
        
    #endif
    
    
    
    normalEC = (modelMatrix * vec4( czm_position, 1.0 )).xyz;
    sunDirectionEC = sunDirection;
    
    // if( isEnableTerrain == 1.0 ){// 开启地形
    
    
    //     vec3 n = czm_octDecode(normalB);
    
    //     n = vec3( -n.x, n.z, n.y );
    
    //     normalEC = normalMatrix * n;
    
    //     sunDirectionEC = normalMatrix * sunDirection;
    
    //     // dotValue = dot( sunDirection, normalize( temp.xyz ) );
    
    // }else{// 关闭地形
    
    //     normalEC = (modelMatrix * vec4( czm_position, 1.0 )).xyz;
    
    //     sunDirectionEC = sunDirection;
    
    //     // dotValue = dot( sunDirection, normalize( PositionWS.xyz ) );
    
    // }
}

```



```
#version 300 es
#define varying in
out highp vec4 pc_fragColor;
#define gl_FragColor pc_fragColor
#define gl_FragDepthEXT gl_FragDepth
#define texture2D texture
#define textureCube texture
#define texture2DProj textureProj
#define texture2DLodEXT textureLod
#define texture2DProjLodEXT textureProjLod
#define textureCubeLodEXT textureLod
#define texture2DGradEXT textureGrad
#define texture2DProjGradEXT textureProjGrad
#define textureCubeGradEXT textureGrad
precision highp float;
precision highp int;
#define HIGH_PRECISION
#define SHADER_NAME ShaderMaterial
#define GAMMA_FACTOR 1.5
#define USE_FOG
#define FOG_EXP2
#define USE_SHADOWMAP
#define SHADOWMAP_TYPE_PCF_SOFT
uniform mat4 viewMatrix;
uniform vec3 cameraPosition;
uniform bool isOrthographic;

// For a discussion of what this is, please read this: http://lousodrome.net/blog/light/2013/05/26/gamma-correct-and-hdr-rendering-in-a-32-bits-buffer/


vec4 LinearToLinear( in vec4 value ) {
    return value;
}
vec4 GammaToLinear( in vec4 value, in float gammaFactor ) {
    return vec4( pow( value.rgb, vec3( gammaFactor ) ), value.a );
}
vec4 LinearToGamma( in vec4 value, in float gammaFactor ) {
    return vec4( pow( value.rgb, vec3( 1.0 / gammaFactor ) ), value.a );
}
vec4 sRGBToLinear( in vec4 value ) {
    return vec4( mix( pow( value.rgb * 0.9478672986 + vec3( 0.0521327014 ), vec3( 2.4 ) ), value.rgb * 0.0773993808, vec3( lessThanEqual( value.rgb, vec3( 0.04045 ) ) ) ), value.a );
}
vec4 LinearTosRGB( in vec4 value ) {
    return vec4( mix( pow( value.rgb, vec3( 0.41666 ) ) * 1.055 - vec3( 0.055 ), value.rgb * 12.92, vec3( lessThanEqual( value.rgb, vec3( 0.0031308 ) ) ) ), value.a );
}
vec4 RGBEToLinear( in vec4 value ) {
    return vec4( value.rgb * exp2( value.a * 255.0 - 128.0 ), 1.0 );
}
vec4 LinearToRGBE( in vec4 value ) {
    float maxComponent = max( max( value.r, value.g ), value.b );
    float fExp = clamp( ceil( log2( maxComponent ) ), -128.0, 127.0 );
    return vec4( value.rgb / exp2( fExp ), ( fExp + 128.0 ) / 255.0 );
    // return vec4( value.brg, ( 3.0 + 128.0 ) / 256.0 );
}
// reference: http://iwasbeingirony.blogspot.ca/2010/06/difference-between-rgbm-and-rgbd.html
vec4 RGBMToLinear( in vec4 value, in float maxRange ) {
    return vec4( value.rgb * value.a * maxRange, 1.0 );
}
vec4 LinearToRGBM( in vec4 value, in float maxRange ) {
    float maxRGB = max( value.r, max( value.g, value.b ) );
    float M = clamp( maxRGB / maxRange, 0.0, 1.0 );
    M = ceil( M * 255.0 ) / 255.0;
    return vec4( value.rgb / ( M * maxRange ), M );
}
// reference: http://iwasbeingirony.blogspot.ca/2010/06/difference-between-rgbm-and-rgbd.html
vec4 RGBDToLinear( in vec4 value, in float maxRange ) {
    return vec4( value.rgb * ( ( maxRange / 255.0 ) / value.a ), 1.0 );
}
vec4 LinearToRGBD( in vec4 value, in float maxRange ) {
    float maxRGB = max( value.r, max( value.g, value.b ) );
    float D = max( maxRange / maxRGB, 1.0 );
    // NOTE: The implementation with min causes the shader to not compile on
    
    // a common Alcatel A502DL in Chrome 78/Android 8.1. Some research suggests 
    // that the chipset is Mediatek MT6739 w/ IMG PowerVR GE8100 GPU.
    // D = min( floor( D ) / 255.0, 1.0 );
    D = clamp( floor( D ) / 255.0, 0.0, 1.0 );
    return vec4( value.rgb * ( D * ( 255.0 / maxRange ) ), D );
}
// LogLuv reference: http://graphicrants.blogspot.ca/2009/04/rgbm-color-encoding.html

// M matrix, for encoding
const mat3 cLogLuvM = mat3( 0.2209, 0.3390, 0.4184, 0.1138, 0.6780, 0.7319, 0.0102, 0.1130, 0.2969 );
vec4 LinearToLogLuv( in vec4 value ) {
    vec3 Xp_Y_XYZp = cLogLuvM * value.rgb;
    Xp_Y_XYZp = max( Xp_Y_XYZp, vec3( 1e-6, 1e-6, 1e-6 ) );
    vec4 vResult;
    vResult.xy = Xp_Y_XYZp.xy / Xp_Y_XYZp.z;
    float Le = 2.0 * log2(Xp_Y_XYZp.y) + 127.0;
    vResult.w = fract( Le );
    vResult.z = ( Le - ( floor( vResult.w * 255.0 ) ) / 255.0 ) / 255.0;
    return vResult;
}
// Inverse M matrix, for decoding
const mat3 cLogLuvInverseM = mat3( 6.0014, -2.7008, -1.7996, -1.3320, 3.1029, -5.7721, 0.3008, -1.0882, 5.6268 );
vec4 LogLuvToLinear( in vec4 value ) {
    float Le = value.z * 255.0 + value.w;
    vec3 Xp_Y_XYZp;
    Xp_Y_XYZp.y = exp2( ( Le - 127.0 ) / 2.0 );
    Xp_Y_XYZp.z = Xp_Y_XYZp.y / value.y;
    Xp_Y_XYZp.x = value.x * Xp_Y_XYZp.z;
    vec3 vRGB = cLogLuvInverseM * Xp_Y_XYZp.rgb;
    return vec4( max( vRGB, 0.0 ), 1.0 );
}
vec4 linearToOutputTexel( vec4 value ) {
    return LinearToGamma( value, float( GAMMA_FACTOR ) );
}
//varying vec4 Position;
//precision highp float;

#define PI 3.141592653589793
#define PI2 6.283185307179586
#define PI_HALF 1.5707963267948966
#define RECIPROCAL_PI 0.3183098861837907
#define RECIPROCAL_PI2 0.15915494309189535
#define EPSILON 1e-6

#ifndef saturate
    // <tonemapping_pars_fragment> may have defined saturate() already
    #define saturate(a) clamp( a, 0.0, 1.0 )
#endif
#define whiteComplement(a) ( 1.0 - saturate( a ) )

float pow2( const in float x ) {
    return x*x;
}
float pow3( const in float x ) {
    return x*x*x;
}
float pow4( const in float x ) {
    float x2 = x*x;
    return x2*x2;
}
float average( const in vec3 color ) {
    return dot( color, vec3( 0.3333 ) );
}
// expects values in the range of [0, 1]x[0, 1], returns values in the [0, 1] range.
// do not collapse into a single function per: http://byteblacksmith.com/improvements-to-the-canonical-one-liner-glsl-rand-for-opengl-es-2-0/
highp float rand( const in vec2 uv ) {
    const highp float a = 12.9898, b = 78.233, c = 43758.5453;
    highp float dt = dot( uv.xy, vec2( a, b ) ), sn = mod( dt, PI );
    return fract(sin(sn) * c);
}
#ifdef HIGH_PRECISION
    float precisionSafeLength( vec3 v ) {
        return length( v );
    }
#else
    float max3( vec3 v ) {
        return max( max( v.x, v.y ), v.z );
    }
    float precisionSafeLength( vec3 v ) {
        float maxComponent = max3( abs( v ) );
        return length( v / maxComponent ) * maxComponent;
    }
#endif

struct IncidentLight {
    vec3 color;
    vec3 direction;
    bool visible;
};
struct ReflectedLight {
    vec3 directDiffuse;
    vec3 directSpecular;
    vec3 indirectDiffuse;
    vec3 indirectSpecular;
};
struct GeometricContext {
    vec3 position;
    vec3 normal;
    vec3 viewDir;
    #ifdef CLEARCOAT
        vec3 clearcoatNormal;
    #endif
};
vec3 transformDirection( in vec3 dir, in mat4 matrix ) {
    return normalize( ( matrix * vec4( dir, 0.0 ) ).xyz );
}
vec3 inverseTransformDirection( in vec3 dir, in mat4 matrix ) {
    // dir can be either a direction vector or a normal vector
    // upper-left 3x3 of matrix is assumed to be orthogonal
    
    return normalize( ( vec4( dir, 0.0 ) * matrix ).xyz );
}
vec3 projectOnPlane(in vec3 point, in vec3 pointOnPlane, in vec3 planeNormal ) {
    float distance = dot( planeNormal, point - pointOnPlane );
    return - distance * planeNormal + point;
}
float sideOfPlane( in vec3 point, in vec3 pointOnPlane, in vec3 planeNormal ) {
    return sign( dot( point - pointOnPlane, planeNormal ) );
}
vec3 linePlaneIntersect( in vec3 pointOnLine, in vec3 lineDirection, in vec3 pointOnPlane, in vec3 planeNormal ) {
    return lineDirection * ( dot( planeNormal, pointOnPlane - pointOnLine ) / dot( planeNormal, lineDirection ) ) + pointOnLine;
}
mat3 transposeMat3( const in mat3 m ) {
    mat3 tmp;
    tmp[ 0 ] = vec3( m[ 0 ].x, m[ 1 ].x, m[ 2 ].x );
    tmp[ 1 ] = vec3( m[ 0 ].y, m[ 1 ].y, m[ 2 ].y );
    tmp[ 2 ] = vec3( m[ 0 ].z, m[ 1 ].z, m[ 2 ].z );
    return tmp;
}
// https://en.wikipedia.org/wiki/Relative_luminance
float linearToRelativeLuminance( const in vec3 color ) {
    vec3 weights = vec3( 0.2126, 0.7152, 0.0722 );
    return dot( weights, color.rgb );
}
// @THREE-Modification Cartesian3 to webgl
vec3 czm_converPosition( vec3 origin ) {
    vec3 res = vec3( 0.0 );
    res.x = -origin.x;
    res.y = origin.z;
    res.z = origin.y;
    return res;
}
// @THREE-Modification vector applyQuaternion
vec3 applyQuaternion ( vec3 v, vec4 q ) {
    float ix = q.w * v.x + q.y * v.z - q.z * v.y;
    float iy = q.w * v.y + q.z * v.x - q.x * v.z;
    float iz = q.w * v.z + q.x * v.y - q.y * v.x;
    float iw = - q.x * v.x - q.y * v.y - q.z * v.z;
    return vec3( ix * q.w + iw * ( -q.x ) + iy * ( -q.z ) - iz * ( -q.y ), iy * q.w + iw * ( -q.y ) + iz * ( -q.x ) - ix * ( -q.z ), iz * q.w + iw * ( -q.z ) + ix * ( -q.y ) - iy * ( -q.x ) );
}
bool isPerspectiveMatrix( mat4 m ) {
    return m[ 2 ][ 3 ] == - 1.0;
}
vec2 equirectUv( in vec3 dir ) {
    // dir is assumed to be unit length
    
    float u = atan( dir.z, dir.x ) * RECIPROCAL_PI2 + 0.5;
    float v = asin( clamp( dir.y, - 1.0, 1.0 ) ) * RECIPROCAL_PI + 0.5;
    return vec2( u, v );
}
vec3 packNormalToRGB( const in vec3 normal ) {
    return normalize( normal ) * 0.5 + 0.5;
}
vec3 unpackRGBToNormal( const in vec3 rgb ) {
    return 2.0 * rgb.xyz - 1.0;
}
const float PackUpscale = 256. / 255.; // fraction -> 0..1 (including 1)

const float UnpackDownscale = 255. / 256.; // 0..1 -> fraction (excluding 1)


const vec3 PackFactors = vec3( 256. * 256. * 256., 256. * 256., 256. );
const vec4 UnpackFactors = UnpackDownscale / vec4( PackFactors, 1. );
const float ShiftRight8 = 1. / 256.;
vec4 packDepthToRGBA( const in float v ) {
    vec4 r = vec4( fract( v * PackFactors ), v );
    r.yzw -= r.xyz * ShiftRight8; // tidy overflow
    
    return r * PackUpscale;
}
float unpackRGBAToDepth( const in vec4 v ) {
    return dot( v, UnpackFactors );
}
vec4 pack2HalfToRGBA( vec2 v ) {
    vec4 r = vec4( v.x, fract( v.x * 255.0 ), v.y, fract( v.y * 255.0 ));
    return vec4( r.x - r.y / 255.0, r.y, r.z - r.w / 255.0, r.w);
}
vec2 unpackRGBATo2Half( vec4 v ) {
    return vec2( v.x + ( v.y / 255.0 ), v.z + ( v.w / 255.0 ) );
}
// NOTE: viewZ/eyeZ is < 0 when in front of the camera per OpenGL conventions

float viewZToOrthographicDepth( const in float viewZ, const in float near, const in float far ) {
    return ( viewZ + near ) / ( near - far );
}
float orthographicDepthToViewZ( const in float linearClipZ, const in float near, const in float far ) {
    return linearClipZ * ( near - far ) - near;
}
float viewZToPerspectiveDepth( const in float viewZ, const in float near, const in float far ) {
    return (( near + viewZ ) * far ) / (( far - near ) * viewZ );
}
float perspectiveDepthToViewZ( const in float invClipZ, const in float near, const in float far ) {
    return ( near * far ) / ( ( far - near ) * invClipZ - far );
}
#ifdef USE_FOG
    
    uniform vec3 fogColor;
    varying float fogDepth;
    // @THREE-Modification
    
    uniform float fogAlpha;
    #ifdef FOG_EXP2
        
        uniform float fogDensity;
    #else
        
        uniform float fogNear;
        uniform float fogFar;
    #endif
    
#endif



// Analytical approximation of the DFG LUT, one half of the
// split-sum approximation used in indirect specular lighting.
// via 'environmentBRDF' from "Physically Based Shading on Mobile"
// https://www.unrealengine.com/blog/physically-based-shading-on-mobile - environmentBRDF for GGX on mobile
vec2 integrateSpecularBRDF( const in float dotNV, const in float roughness ) {
    const vec4 c0 = vec4( - 1, - 0.0275, - 0.572, 0.022 );
    const vec4 c1 = vec4( 1, 0.0425, 1.04, - 0.04 );
    vec4 r = roughness * c0 + c1;
    float a004 = min( r.x * r.x, exp2( - 9.28 * dotNV ) ) * r.x + r.y;
    return vec2( -1.04, 1.04 ) * a004 + r.zw;
}
float punctualLightIntensityToIrradianceFactor( const in float lightDistance, const in float cutoffDistance, const in float decayExponent ) {
    #if defined ( PHYSICALLY_CORRECT_LIGHTS )
        
        // based upon Frostbite 3 Moving to Physically-based Rendering
        // page 32, equation 26: E[window1]
        // https://seblagarde.files.wordpress.com/2015/07/course_notes_moving_frostbite_to_pbr_v32.pdf
        // this is intended to be used on spot and point lights who are represented as luminous intensity
        // but who must be converted to luminous irradiance for surface lighting calculation
        float distanceFalloff = 1.0 / max( pow( lightDistance, decayExponent ), 0.01 );
        if( cutoffDistance > 0.0 ) {
            distanceFalloff *= pow2( saturate( 1.0 - pow4( lightDistance / cutoffDistance ) ) );
        }
        return distanceFalloff;
    #else
        
        if( cutoffDistance > 0.0 && decayExponent > 0.0 ) {
            return pow( saturate( -lightDistance / cutoffDistance + 1.0 ), decayExponent );
        }
        return 1.0;
    #endif
}
vec3 BRDF_Diffuse_Lambert( const in vec3 diffuseColor ) {
    return RECIPROCAL_PI * diffuseColor;
}
// validated

vec3 F_Schlick( const in vec3 specularColor, const in float dotLH ) {
    // Original approximation by Christophe Schlick '94
    // float fresnel = pow( 1.0 - dotLH, 5.0 );
    
    // Optimized variant (presented by Epic at SIGGRAPH '13)
    // https://cdn2.unrealengine.com/Resources/files/2013SiggraphPresentationsNotes-26915738.pdf
    float fresnel = exp2( ( -5.55473 * dotLH - 6.98316 ) * dotLH );
    return ( 1.0 - specularColor ) * fresnel + specularColor;
}
// validated

vec3 F_Schlick_RoughnessDependent( const in vec3 F0, const in float dotNV, const in float roughness ) {
    // See F_Schlick
    float fresnel = exp2( ( -5.55473 * dotNV - 6.98316 ) * dotNV );
    vec3 Fr = max( vec3( 1.0 - roughness ), F0 ) - F0;
    return Fr * fresnel + F0;
}
// Microfacet Models for Refraction through Rough Surfaces - equation (34)
// http://graphicrants.blogspot.com/2013/08/specular-brdf-reference.html
// alpha is "roughness squared" in Disney’s reparameterization
float G_GGX_Smith( const in float alpha, const in float dotNL, const in float dotNV ) {
    // geometry term (normalized) = G(l)⋅G(v) / 4(n⋅l)(n⋅v)
    // also see #12151
    
    float a2 = pow2( alpha );
    float gl = dotNL + sqrt( a2 + ( 1.0 - a2 ) * pow2( dotNL ) );
    float gv = dotNV + sqrt( a2 + ( 1.0 - a2 ) * pow2( dotNV ) );
    return 1.0 / ( gl * gv );
}
// validated

// Moving Frostbite to Physically Based Rendering 3.0 - page 12, listing 2
// https://seblagarde.files.wordpress.com/2015/07/course_notes_moving_frostbite_to_pbr_v32.pdf
float G_GGX_SmithCorrelated( const in float alpha, const in float dotNL, const in float dotNV ) {
    float a2 = pow2( alpha );
    
    // dotNL and dotNV are explicitly swapped. This is not a mistake.
    
    float gv = dotNL * sqrt( a2 + ( 1.0 - a2 ) * pow2( dotNV ) );
    float gl = dotNV * sqrt( a2 + ( 1.0 - a2 ) * pow2( dotNL ) );
    return 0.5 / max( gv + gl, EPSILON );
}
// Microfacet Models for Refraction through Rough Surfaces - equation (33)
// http://graphicrants.blogspot.com/2013/08/specular-brdf-reference.html
// alpha is "roughness squared" in Disney’s reparameterization
float D_GGX( const in float alpha, const in float dotNH ) {
    float a2 = pow2( alpha );
    float denom = pow2( dotNH ) * ( a2 - 1.0 ) + 1.0; // avoid alpha = 0 with dotNH = 1
    
    
    return RECIPROCAL_PI * a2 / pow2( denom );
}
// GGX Distribution, Schlick Fresnel, GGX-Smith Visibility
vec3 BRDF_Specular_GGX( const in IncidentLight incidentLight, const in vec3 viewDir, const in vec3 normal, const in vec3 specularColor, const in float roughness ) {
    float alpha = pow2( roughness ); // UE4's roughness
    
    
    vec3 halfDir = normalize( incidentLight.direction + viewDir );
    float dotNL = saturate( dot( normal, incidentLight.direction ) );
    float dotNV = saturate( dot( normal, viewDir ) );
    float dotNH = saturate( dot( normal, halfDir ) );
    float dotLH = saturate( dot( incidentLight.direction, halfDir ) );
    vec3 F = F_Schlick( specularColor, dotLH );
    float G = G_GGX_SmithCorrelated( alpha, dotNL, dotNV );
    float D = D_GGX( alpha, dotNH );
    return F * ( G * D );
}
// validated

// Rect Area Light

// Real-Time Polygonal-Light Shading with Linearly Transformed Cosines
// by Eric Heitz, Jonathan Dupuy, Stephen Hill and David Neubelt
// code: https://github.com/selfshadow/ltc_code/

vec2 LTC_Uv( const in vec3 N, const in vec3 V, const in float roughness ) {
    const float LUT_SIZE = 64.0;
    const float LUT_SCALE = ( LUT_SIZE - 1.0 ) / LUT_SIZE;
    const float LUT_BIAS = 0.5 / LUT_SIZE;
    float dotNV = saturate( dot( N, V ) );
    
    // texture parameterized by sqrt( GGX alpha ) and sqrt( 1 - cos( theta ) )
    
    vec2 uv = vec2( roughness, sqrt( 1.0 - dotNV ) );
    uv = uv * LUT_SCALE + LUT_BIAS;
    return uv;
}
float LTC_ClippedSphereFormFactor( const in vec3 f ) {
    // Real-Time Area Lighting: a Journey from Research to Production (p.102)
    // An approximation of the form factor of a horizon-clipped rectangle.
    
    float l = length( f );
    return max( ( l * l + f.z ) / ( l + 1.0 ), 0.0 );
}
vec3 LTC_EdgeVectorFormFactor( const in vec3 v1, const in vec3 v2 ) {
    float x = dot( v1, v2 );
    float y = abs( x );
    
    // rational polynomial approximation to theta / sin( theta ) / 2PI
    
    float a = 0.8543985 + ( 0.4965155 + 0.0145206 * y ) * y;
    float b = 3.4175940 + ( 4.1616724 + y ) * y;
    float v = a / b;
    float theta_sintheta = ( x > 0.0 ) ? v : 0.5 * inversesqrt( max( 1.0 - x * x, 1e-7 ) ) - v;
    return cross( v1, v2 ) * theta_sintheta;
}
vec3 LTC_Evaluate( const in vec3 N, const in vec3 V, const in vec3 P, const in mat3 mInv, const in vec3 rectCoords[ 4 ] ) {
    // bail if point is on back side of plane of light
    // assumes ccw winding order of light vertices
    vec3 v1 = rectCoords[ 1 ] - rectCoords[ 0 ];
    vec3 v2 = rectCoords[ 3 ] - rectCoords[ 0 ];
    vec3 lightNormal = cross( v1, v2 );
    if( dot( lightNormal, P - rectCoords[ 0 ] ) < 0.0 ) return vec3( 0.0 );
    
    // construct orthonormal basis around N
    
    vec3 T1, T2;
    T1 = normalize( V - N * dot( V, N ) );
    T2 = - cross( N, T1 ); // negated from paper; possibly due to a different handedness of world coordinate system
    
    
    // compute transform
    mat3 mat = mInv * transposeMat3( mat3( T1, T2, N ) );
    
    // transform rect
    
    vec3 coords[ 4 ];
    coords[ 0 ] = mat * ( rectCoords[ 0 ] - P );
    coords[ 1 ] = mat * ( rectCoords[ 1 ] - P );
    coords[ 2 ] = mat * ( rectCoords[ 2 ] - P );
    coords[ 3 ] = mat * ( rectCoords[ 3 ] - P );
    
    // project rect onto sphere
    
    coords[ 0 ] = normalize( coords[ 0 ] );
    coords[ 1 ] = normalize( coords[ 1 ] );
    coords[ 2 ] = normalize( coords[ 2 ] );
    coords[ 3 ] = normalize( coords[ 3 ] );
    
    // calculate vector form factor
    
    vec3 vectorFormFactor = vec3( 0.0 );
    vectorFormFactor += LTC_EdgeVectorFormFactor( coords[ 0 ], coords[ 1 ] );
    vectorFormFactor += LTC_EdgeVectorFormFactor( coords[ 1 ], coords[ 2 ] );
    vectorFormFactor += LTC_EdgeVectorFormFactor( coords[ 2 ], coords[ 3 ] );
    vectorFormFactor += LTC_EdgeVectorFormFactor( coords[ 3 ], coords[ 0 ] );
    
    // adjust for horizon clipping
    
    float result = LTC_ClippedSphereFormFactor( vectorFormFactor );
    /*
    // alternate method of adjusting for horizon clipping (see referece)
    // refactoring required
    float len = length( vectorFormFactor );
    float z = vectorFormFactor.z / len;
    
    const float LUT_SIZE = 64.0;
    const float LUT_SCALE = ( LUT_SIZE - 1.0 ) / LUT_SIZE;
    const float LUT_BIAS = 0.5 / LUT_SIZE;
    
    // tabulated horizon-clipped sphere, apparently...
    vec2 uv = vec2( z * 0.5 + 0.5, len );
    uv = uv * LUT_SCALE + LUT_BIAS;
    
    float scale = texture2D( ltc_2, uv ).w;
    
    float result = len * scale;
    */
    
    return vec3( result );
}
// End Rect Area Light

// ref: https://www.unrealengine.com/blog/physically-based-shading-on-mobile - environmentBRDF for GGX on mobile
vec3 BRDF_Specular_GGX_Environment( const in vec3 viewDir, const in vec3 normal, const in vec3 specularColor, const in float roughness ) {
    float dotNV = saturate( dot( normal, viewDir ) );
    vec2 brdf = integrateSpecularBRDF( dotNV, roughness );
    return specularColor * brdf.x + brdf.y;
}
// validated

// Fdez-Agüera's "Multiple-Scattering Microfacet Model for Real-Time Image Based Lighting"
// Approximates multiscattering in order to preserve energy.
// http://www.jcgt.org/published/0008/01/03/
void BRDF_Specular_Multiscattering_Environment( const in GeometricContext geometry, const in vec3 specularColor, const in float roughness, inout vec3 singleScatter, inout vec3 multiScatter ) {
    float dotNV = saturate( dot( geometry.normal, geometry.viewDir ) );
    vec3 F = F_Schlick_RoughnessDependent( specularColor, dotNV, roughness );
    vec2 brdf = integrateSpecularBRDF( dotNV, roughness );
    vec3 FssEss = F * brdf.x + brdf.y;
    float Ess = brdf.x + brdf.y;
    float Ems = 1.0 - Ess;
    vec3 Favg = specularColor + ( 1.0 - specularColor ) * 0.047619; // 1/21
    
    vec3 Fms = FssEss * Favg / ( 1.0 - Ems * Favg );
    singleScatter += FssEss;
    multiScatter += Fms * Ems;
}
float G_BlinnPhong_Implicit( /* const in float dotNL, const in float dotNV */ ) {
    // geometry term is (n dot l)(n dot v) / 4(n dot l)(n dot v)
    return 0.25;
}
float D_BlinnPhong( const in float shininess, const in float dotNH ) {
    return RECIPROCAL_PI * ( shininess * 0.5 + 1.0 ) * pow( dotNH, shininess );
}
vec3 BRDF_Specular_BlinnPhong( const in IncidentLight incidentLight, const in GeometricContext geometry, const in vec3 specularColor, const in float shininess ) {
    vec3 halfDir = normalize( incidentLight.direction + geometry.viewDir );
    
    //float dotNL = saturate( dot( geometry.normal, incidentLight.direction ) );
    
    //float dotNV = saturate( dot( geometry.normal, geometry.viewDir ) );
    float dotNH = saturate( dot( geometry.normal, halfDir ) );
    float dotLH = saturate( dot( incidentLight.direction, halfDir ) );
    vec3 F = F_Schlick( specularColor, dotLH );
    float G = G_BlinnPhong_Implicit( /* dotNL, dotNV */ );
    float D = D_BlinnPhong( shininess, dotNH );
    return F * ( G * D );
}
// validated

// source: http://simonstechblog.blogspot.ca/2011/12/microfacet-brdf.html
float GGXRoughnessToBlinnExponent( const in float ggxRoughness ) {
    return ( 2.0 / pow2( ggxRoughness + 0.0001 ) - 2.0 );
}
float BlinnExponentToGGXRoughness( const in float blinnExponent ) {
    return sqrt( 2.0 / ( blinnExponent + 2.0 ) );
}
#if defined( USE_SHEEN )
    
    // https://github.com/google/filament/blob/master/shaders/src/brdf.fs#L94
    float D_Charlie(float roughness, float NoH) {
        // Estevez and Kulla 2017, "Production Friendly Microfacet Sheen BRDF"
        float invAlpha = 1.0 / roughness;
        float cos2h = NoH * NoH;
        float sin2h = max(1.0 - cos2h, 0.0078125); // 2^(-14/2), so sin2h^2 > 0 in fp16
        
        return (2.0 + invAlpha) * pow(sin2h, invAlpha * 0.5) / (2.0 * PI);
    }
    // https://github.com/google/filament/blob/master/shaders/src/brdf.fs#L136
    float V_Neubelt(float NoV, float NoL) {
        // Neubelt and Pettineo 2013, "Crafting a Next-gen Material Pipeline for The Order: 1886"
        return saturate(1.0 / (4.0 * (NoL + NoV - NoL * NoV)));
    }
    vec3 BRDF_Specular_Sheen( const in float roughness, const in vec3 L, const in GeometricContext geometry, vec3 specularColor ) {
        vec3 N = geometry.normal;
        vec3 V = geometry.viewDir;
        vec3 H = normalize( V + L );
        float dotNH = saturate( dot( N, H ) );
        return specularColor * D_Charlie( roughness, dotNH ) * V_Neubelt( dot(N, V), dot(N, L) );
    }
#endif


uniform bool receiveShadow;
uniform vec3 ambientLightColor;
uniform vec3 lightProbe[ 9 ];

// get the irradiance (radiance convolved with cosine lobe) at the point 'normal' on the unit sphere

// source: https://graphics.stanford.edu/papers/envmap/envmap.pdf
vec3 shGetIrradianceAt( in vec3 normal, in vec3 shCoefficients[ 9 ] ) {
    // normal is assumed to have unit length
    
    float x = normal.x, y = normal.y, z = normal.z;
    
    // band 0
    
    vec3 result = shCoefficients[ 0 ] * 0.886227;
    
    // band 1
    
    result += shCoefficients[ 1 ] * 2.0 * 0.511664 * y;
    result += shCoefficients[ 2 ] * 2.0 * 0.511664 * z;
    result += shCoefficients[ 3 ] * 2.0 * 0.511664 * x;
    
    // band 2
    
    result += shCoefficients[ 4 ] * 2.0 * 0.429043 * x * y;
    result += shCoefficients[ 5 ] * 2.0 * 0.429043 * y * z;
    result += shCoefficients[ 6 ] * ( 0.743125 * z * z - 0.247708 );
    result += shCoefficients[ 7 ] * 2.0 * 0.429043 * x * z;
    result += shCoefficients[ 8 ] * 0.429043 * ( x * x - y * y );
    return result;
}
vec3 getLightProbeIrradiance( const in vec3 lightProbe[ 9 ], const in GeometricContext geometry ) {
    vec3 worldNormal = inverseTransformDirection( geometry.normal, viewMatrix );
    vec3 irradiance = shGetIrradianceAt( worldNormal, lightProbe );
    return irradiance;
}
vec3 getAmbientLightIrradiance( const in vec3 ambientLightColor ) {
    vec3 irradiance = ambientLightColor;
    #ifndef PHYSICALLY_CORRECT_LIGHTS
        
        irradiance *= PI;
    #endif
    
    return irradiance;
}
#if 3 > 0
    
    struct DirectionalLight {
        vec3 direction;
        vec3 color;
    };
    uniform DirectionalLight directionalLights[ 3 ];
    void getDirectionalDirectLightIrradiance( const in DirectionalLight directionalLight, const in GeometricContext geometry, out IncidentLight directLight ) {
        directLight.color = directionalLight.color;
        directLight.direction = directionalLight.direction;
        directLight.visible = true;
    }
#endif


#if 0 > 0
    
    struct PointLight {
        vec3 position;
        vec3 color;
        float distance;
        float decay;
    };
    uniform PointLight pointLights[ 0 ];
    
    // directLight is an out parameter as having it as a return value caused compiler errors on some devices
    
    void getPointDirectLightIrradiance( const in PointLight pointLight, const in GeometricContext geometry, out IncidentLight directLight ) {
        vec3 lVector = pointLight.position - geometry.position;
        directLight.direction = normalize( lVector );
        float lightDistance = length( lVector );
        directLight.color = pointLight.color;
        directLight.color *= punctualLightIntensityToIrradianceFactor( lightDistance, pointLight.distance, pointLight.decay );
        directLight.visible = ( directLight.color ! = vec3( 0.0 ) );
    }
#endif


#if 0 > 0
    
    struct SpotLight {
        vec3 position;
        vec3 direction;
        vec3 color;
        float distance;
        float decay;
        float coneCos;
        float penumbraCos;
    };
    uniform SpotLight spotLights[ 0 ];
    
    // directLight is an out parameter as having it as a return value caused compiler errors on some devices
    
    void getSpotDirectLightIrradiance( const in SpotLight spotLight, const in GeometricContext geometry, out IncidentLight directLight ) {
        vec3 lVector = spotLight.position - geometry.position;
        directLight.direction = normalize( lVector );
        float lightDistance = length( lVector );
        float angleCos = dot( directLight.direction, spotLight.direction );
        if ( angleCos > spotLight.coneCos ) {
            float spotEffect = smoothstep( spotLight.coneCos, spotLight.penumbraCos, angleCos );
            directLight.color = spotLight.color;
            directLight.color *= spotEffect * punctualLightIntensityToIrradianceFactor( lightDistance, spotLight.distance, spotLight.decay );
            directLight.visible = true;
        }
        else {
            directLight.color = vec3( 0.0 );
            directLight.visible = false;
        }
    
    }
#endif


#if 0 > 0
    
    struct RectAreaLight {
        vec3 color;
        vec3 position;
        vec3 halfWidth;
        vec3 halfHeight;
    };
    
    // Pre-computed values of LinearTransformedCosine approximation of BRDF
    
    // BRDF approximation Texture is 64x64
    uniform sampler2D ltc_1; // RGBA Float
    
    uniform sampler2D ltc_2; // RGBA Float
    
    
    uniform RectAreaLight rectAreaLights[ 0 ];
#endif


#if 1 > 0
    
    struct HemisphereLight {
        vec3 direction;
        vec3 skyColor;
        vec3 groundColor;
    };
    uniform HemisphereLight hemisphereLights[ 1 ];
    vec3 getHemisphereLightIrradiance( const in HemisphereLight hemiLight, const in GeometricContext geometry ) {
        float dotNL = dot( geometry.normal, hemiLight.direction );
        float hemiDiffuseWeight = 0.5 * dotNL + 0.5;
        vec3 irradiance = mix( hemiLight.groundColor, hemiLight.skyColor, hemiDiffuseWeight );
        #ifndef PHYSICALLY_CORRECT_LIGHTS
            
            irradiance *= PI;
        #endif
        
        return irradiance;
    }
#endif


#ifdef USE_SHADOWMAP
    
    #if 1 > 0
        
        uniform sampler2D directionalShadowMap[ 1 ];
        varying vec4 vDirectionalShadowCoord[ 1 ];
        struct DirectionalLightShadow {
            float shadowBias;
            float shadowNormalBias;
            float shadowRadius;
            vec2 shadowMapSize;
        };
        uniform DirectionalLightShadow directionalLightShadows[ 1 ];
    #endif
    
    #if 0 > 0
        
        uniform sampler2D spotShadowMap[ 0 ];
        varying vec4 vSpotShadowCoord[ 0 ];
        struct SpotLightShadow {
            float shadowBias;
            float shadowNormalBias;
            float shadowRadius;
            vec2 shadowMapSize;
        };
        uniform SpotLightShadow spotLightShadows[ 0 ];
    #endif
    
    #if 0 > 0
        
        uniform sampler2D pointShadowMap[ 0 ];
        varying vec4 vPointShadowCoord[ 0 ];
        struct PointLightShadow {
            float shadowBias;
            float shadowNormalBias;
            float shadowRadius;
            vec2 shadowMapSize;
            float shadowCameraNear;
            float shadowCameraFar;
        };
        uniform PointLightShadow pointLightShadows[ 0 ];
    #endif
    
    /*
    #if 0 > 0
        
        // TODO (abelnation): create uniforms for area light shadows
        
    #endif
    */
    
    float texture2DCompare( sampler2D depths, vec2 uv, float compare ) {
        return step( compare, unpackRGBAToDepth( texture2D( depths, uv ) ) );
    }
    vec2 texture2DDistribution( sampler2D shadow, vec2 uv ) {
        return unpackRGBATo2Half( texture2D( shadow, uv ) );
    }
    float VSMShadow (sampler2D shadow, vec2 uv, float compare ) {
        float occlusion = 1.0;
        vec2 distribution = texture2DDistribution( shadow, uv );
        float hard_shadow = step( compare, distribution.x ); // Hard Shadow
        
        
        if (hard_shadow ! = 1.0 ) {
            float distance = compare - distribution.x ;
            float variance = max( 0.00000, distribution.y * distribution.y );
            float softness_probability = variance / (variance + distance * distance ); // Chebeyshevs inequality
            
            softness_probability = clamp( ( softness_probability - 0.3 ) / ( 0.95 - 0.3 ), 0.0, 1.0 ); // 0.3 reduces light bleed
            
            occlusion = clamp( max( hard_shadow, softness_probability ), 0.0, 1.0 );
        }
        return occlusion;
    }
    float getShadow( sampler2D shadowMap, vec2 shadowMapSize, float shadowBias, float shadowRadius, vec4 shadowCoord ) {
        float shadow = 1.0;
        shadowCoord.xyz /= shadowCoord.w;
        shadowCoord.z += shadowBias;
        
        // if ( something && something ) breaks ATI OpenGL shader compiler
        
        // if ( all( something, something ) ) using this instead
        
        bvec4 inFrustumVec = bvec4 ( shadowCoord.x >= 0.0, shadowCoord.x <= 1.0, shadowCoord.y >= 0.0, shadowCoord.y <= 1.0 );
        bool inFrustum = all( inFrustumVec );
        bvec2 frustumTestVec = bvec2( inFrustum, shadowCoord.z <= 1.0 );
        bool frustumTest = all( frustumTestVec );
        if ( frustumTest ) {
            #if defined( SHADOWMAP_TYPE_PCF )
                
                vec2 texelSize = vec2( 1.0 ) / shadowMapSize;
                float dx0 = - texelSize.x * shadowRadius;
                float dy0 = - texelSize.y * shadowRadius;
                float dx1 = + texelSize.x * shadowRadius;
                float dy1 = + texelSize.y * shadowRadius;
                float dx2 = dx0 / 2.0;
                float dy2 = dy0 / 2.0;
                float dx3 = dx1 / 2.0;
                float dy3 = dy1 / 2.0;
                shadow = (
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( dx0, dy0 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( 0.0, dy0 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( dx1, dy0 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( dx2, dy2 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( 0.0, dy2 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( dx3, dy2 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( dx0, 0.0 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( dx2, 0.0 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy, shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( dx3, 0.0 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( dx1, 0.0 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( dx2, dy3 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( 0.0, dy3 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( dx3, dy3 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( dx0, dy1 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( 0.0, dy1 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, shadowCoord.xy + vec2( dx1, dy1 ), shadowCoord.z )
                ) * ( 1.0 / 17.0 );
                #elif defined( SHADOWMAP_TYPE_PCF_SOFT )
                
                vec2 texelSize = vec2( 1.0 ) / shadowMapSize;
                float dx = texelSize.x;
                float dy = texelSize.y;
                vec2 uv = shadowCoord.xy;
                vec2 f = fract( uv * shadowMapSize + 0.5 );
                uv -= f * texelSize;
                shadow = (
                texture2DCompare( shadowMap, uv, shadowCoord.z ) +
                texture2DCompare( shadowMap, uv + vec2( dx, 0.0 ), shadowCoord.z ) +
                texture2DCompare( shadowMap, uv + vec2( 0.0, dy ), shadowCoord.z ) +
                texture2DCompare( shadowMap, uv + texelSize, shadowCoord.z ) +
                mix( texture2DCompare( shadowMap, uv + vec2( -dx, 0.0 ), shadowCoord.z ), texture2DCompare( shadowMap, uv + vec2( 2.0 * dx, 0.0 ), shadowCoord.z ), f.x ) +
                mix( texture2DCompare( shadowMap, uv + vec2( -dx, dy ), shadowCoord.z ), texture2DCompare( shadowMap, uv + vec2( 2.0 * dx, dy ), shadowCoord.z ), f.x ) +
                mix( texture2DCompare( shadowMap, uv + vec2( 0.0, -dy ), shadowCoord.z ), texture2DCompare( shadowMap, uv + vec2( 0.0, 2.0 * dy ), shadowCoord.z ), f.y ) +
                mix( texture2DCompare( shadowMap, uv + vec2( dx, -dy ), shadowCoord.z ), texture2DCompare( shadowMap, uv + vec2( dx, 2.0 * dy ), shadowCoord.z ), f.y ) +
                mix( mix( texture2DCompare( shadowMap, uv + vec2( -dx, -dy ), shadowCoord.z ), texture2DCompare( shadowMap, uv + vec2( 2.0 * dx, -dy ), shadowCoord.z ), f.x ), mix( texture2DCompare( shadowMap, uv + vec2( -dx, 2.0 * dy ), shadowCoord.z ), texture2DCompare( shadowMap, uv + vec2( 2.0 * dx, 2.0 * dy ), shadowCoord.z ), f.x ), f.y )
                ) * ( 1.0 / 9.0 );
                #elif defined( SHADOWMAP_TYPE_VSM )
                
                shadow = VSMShadow( shadowMap, shadowCoord.xy, shadowCoord.z );
            #else // no percentage-closer filtering:
                
                shadow = texture2DCompare( shadowMap, shadowCoord.xy, shadowCoord.z );
            #endif
        }
        return shadow;
    }
    // cubeToUV() maps a 3D direction vector suitable for cube texture mapping to a 2D
    // vector suitable for 2D texture mapping. This code uses the following layout for the
    // 2D texture:
    //
    // xzXZ
    //  y Y
    //
    // Y - Positive y direction
    // y - Negative y direction
    // X - Positive x direction
    // x - Negative x direction
    // Z - Positive z direction
    // z - Negative z direction
    //
    // Source and test bed:
    // https://gist.github.com/tschw/da10c43c467ce8afd0c4
    
    vec2 cubeToUV( vec3 v, float texelSizeY ) {
        // Number of texels to avoid at the edge of each square
        
        vec3 absV = abs( v );
        
        // Intersect unit cube
        
        
        float scaleToCube = 1.0 / max( absV.x, max( absV.y, absV.z ) );
        absV *= scaleToCube;
        
        // Apply scale to avoid seams
        
        
        // two texels less per square (one texel will do for NEAREST)
        v *= scaleToCube * ( 1.0 - 2.0 * texelSizeY );
        
        // Unwrap
        
        
        // space: -1 ... 1 range for each square
        //
        // #X##		dim    : = ( 4, 2 )
        //  # #		center : = ( 1, 1 )
        
        vec2 planar = v.xy;
        float almostATexel = 1.5 * texelSizeY;
        float almostOne = 1.0 - almostATexel;
        if ( absV.z >= almostOne ) {
            if ( v.z > 0.0 )
            planar.x = 4.0 - v.x;
        }
        else if ( absV.x >= almostOne ) {
            float signX = sign( v.x );
            planar.x = v.z * signX + 2.0 * signX;
        }
        else if ( absV.y >= almostOne ) {
            float signY = sign( v.y );
            planar.x = v.x + 2.0 * signY + 2.0;
            planar.y = v.z * signY - 2.0;
        }
        // Transform to UV space
        
        // scale : = 0.5 / dim
        // translate : = ( center + 0.5 ) / dim
        return vec2( 0.125, 0.25 ) * planar + vec2( 0.375, 0.75 );
    }
    float getPointShadow( sampler2D shadowMap, vec2 shadowMapSize, float shadowBias, float shadowRadius, vec4 shadowCoord, float shadowCameraNear, float shadowCameraFar ) {
        vec2 texelSize = vec2( 1.0 ) / ( shadowMapSize * vec2( 4.0, 2.0 ) );
        
        // for point lights, the uniform @vShadowCoord is re-purposed to hold
        
        // the vector from the light to the world-space position of the fragment.
        vec3 lightToPosition = shadowCoord.xyz;
        
        // dp = normalized distance from light to fragment position
        
        float dp = ( length( lightToPosition ) - shadowCameraNear ) / ( shadowCameraFar - shadowCameraNear ); // need to clamp?
        
        dp += shadowBias;
        
        // bd3D = base direction 3D
        
        vec3 bd3D = normalize( lightToPosition );
        #if defined( SHADOWMAP_TYPE_PCF ) || defined( SHADOWMAP_TYPE_PCF_SOFT ) || defined( SHADOWMAP_TYPE_VSM )
            
            vec2 offset = vec2( - 1, 1 ) * shadowRadius * texelSize.y;
            return (
            texture2DCompare( shadowMap, cubeToUV( bd3D + offset.xyy, texelSize.y ), dp ) +
            texture2DCompare( shadowMap, cubeToUV( bd3D + offset.yyy, texelSize.y ), dp ) +
            texture2DCompare( shadowMap, cubeToUV( bd3D + offset.xyx, texelSize.y ), dp ) +
            texture2DCompare( shadowMap, cubeToUV( bd3D + offset.yyx, texelSize.y ), dp ) +
            texture2DCompare( shadowMap, cubeToUV( bd3D, texelSize.y ), dp ) +
            texture2DCompare( shadowMap, cubeToUV( bd3D + offset.xxy, texelSize.y ), dp ) +
            texture2DCompare( shadowMap, cubeToUV( bd3D + offset.yxy, texelSize.y ), dp ) +
            texture2DCompare( shadowMap, cubeToUV( bd3D + offset.xxx, texelSize.y ), dp ) +
            texture2DCompare( shadowMap, cubeToUV( bd3D + offset.yxx, texelSize.y ), dp )
            ) * ( 1.0 / 9.0 );
        #else // no percentage-closer filtering
            
            return texture2DCompare( shadowMap, cubeToUV( bd3D, texelSize.y ), dp );
        #endif
    }
#endif


float getShadowMask() {
    float shadow = 1.0;
    #ifdef USE_SHADOWMAP
        
        #if 1 > 0
            
            DirectionalLightShadow directionalLight;
            directionalLight = directionalLightShadows[ 0 ];
            shadow *= receiveShadow ? getShadow( directionalShadowMap[ 0 ], directionalLight.shadowMapSize, directionalLight.shadowBias, directionalLight.shadowRadius, vDirectionalShadowCoord[ 0 ] ) : 1.0;
        #endif
        
        #if 0 > 0
            
            SpotLightShadow spotLight;
        #endif
        
        #if 0 > 0
            
            PointLightShadow pointLight;
        #endif
        
        /*
        #if 0 > 0
            
            // TODO (abelnation): update shadow for Area light
            
        #endif
        */
        
    #endif
    
    return shadow;
}
#if defined( USE_LOGDEPTHBUF ) && defined( USE_LOGDEPTHBUF_EXT )
    
    uniform float logDepthBufFC;
    varying float vFragDepth;
    varying float vIsPerspective;
#endif

varying vec3 PositionWS;
varying vec2 texCoords;
//varying vec3 ModelPostion;

varying float v_distance;
varying vec3 v_fogRayleighColor;
varying vec3 v_fogMieColor;
uniform bool grayFilterEnable;
uniform float grayFilterIndex;
uniform float shadowOpacity;
//uniform float grayMinMax[2];

//uniform float grayFilterPerBar[10];
//uniform vec3 grayFilterColorBar[10];

uniform sampler2D TexSampler0;
uniform sampler2D TexSampler1;
uniform	vec4 textureRectangle0;
uniform	vec4 textureRectangle1;
uniform	vec4 textureTransAndScale0;
uniform	vec4 textureTransAndScale1;
uniform float brightness0;
uniform float brightness1;
uniform float alphaIndex0;
uniform float alphaIndex1;
uniform float isAddEffect0;
uniform float isAddEffect1;
uniform vec4 earthColor0;
uniform vec4 earthColor1;
uniform vec4 earthAddColor0;
uniform vec4 earthAddColor1;
uniform float south1;
uniform float north1;
uniform float southMercatorY1;
uniform float oneOverMercatorHeight1;
uniform float isReProjection;
uniform float south2;
uniform float north2;
uniform float southMercatorY2;
uniform float oneOverMercatorHeight2;
uniform	float Km;
uniform	float Kr;
uniform	float ESun;
uniform int nSamples;
uniform float fSamples;

//uniform float g, //uniform	vec3 v3CameraPosInput;
uniform	vec3 v3LightPosInput;
uniform	float fInnerRadius;
uniform	float fOuterRadius;
uniform float fScaleDepth;
uniform	vec4 inputColor;
uniform vec4 alphaValue;
uniform float night;
uniform float contrast;
uniform float hue;
uniform float saturation;
uniform float textureGamma;
uniform vec4 u_initialColor;
uniform float nightfadeIn;
uniform float nightfadeOut;
uniform float fadeInDist;
uniform float fadeOutDist;
uniform float czm_fogDensity;
uniform sampler2D colorMapping;

// 是否开启颜色叠加 0 关闭 1 开启

uniform float gradientColorOverlayEnable;
// 颜色叠加方向

uniform vec3 mapDirection;
// 叠加使用的渐变纹理

uniform sampler2D gradientColorMap;
// 叠加使用的透明度

uniform float gradientOpacity;

//#define saturate(a) clamp( a, 0.0, 1.0 )

//#define whiteCompliment(a) ( 1.0 - saturate( a ) )
//#define LOG2 1.442695
struct czm_ellipsoid {
    vec3 center;
    vec3 radii;
    vec3 inverseRadii;
    vec3 inverseRadiiSquared;
};

//uniform vec4 earthColor;

//uniform vec4 earthAddColor;
//uniform float isAddEffect;

vec4 depthColor(vec4 color) {
    color.r = color.r * color.r * color.r;
    color.g = color.g * color.g * color.g;
    color.b = color.b * color.b;
    return color;
}
//contrast added by zhgu
vec3 czm_contrast(vec3 rgb, float contrast) {
    vec3 color = mix(vec3(0.5), rgb, contrast);
    color = clamp(color, 0.0, 1.0);
    return color;
}
//hue added by zhgu
vec3 czm_hue(vec3 rgb, float adjustment) {
    const mat3 toYIQ = mat3(0.299, 0.587, 0.114, 0.595716, -0.274453, -0.321263, 0.211456, -0.522591, 0.311135);
    const mat3 toRGB = mat3(1.0, 0.9563, 0.6210, 1.0, -0.2721, -0.6474, 1.0, -1.107, 1.7046);
    vec3 yiq = toYIQ * rgb;
    float hue = atan(yiq.z, yiq.y) + adjustment;
    float chroma = sqrt(yiq.z * yiq.z + yiq.y * yiq.y);
    vec3 color = vec3(yiq.x, chroma * cos(hue), chroma * sin(hue));
    vec3 final = toRGB * color;
    final = clamp(final, 0.0, 1.0);
    return final;
}
//saturation added by zhgu
vec3 czm_saturation(vec3 rgb, float adjustment) {
    const vec3 W = vec3(0.2125, 0.7154, 0.0721);
    vec3 intensity = vec3(dot(rgb, W));
    vec3 color = mix(intensity, rgb, adjustment);
    color = clamp(color, 0.0, 1.0);
    return color;
}
vec4 sampleAndBlend(
float addEffect, vec4 eColor, vec4 addColor, vec4 previousColor, sampler2D sampler_texture, vec2 tileTextureCoordinates, vec4 textureCoordinateRectangle, vec4 textureCoordinateTranslationAndScale, float textureAlphaIndex, float brightness, float south, float north, float southMercatorY, float oneOverMercatorHeight, float isReProjection, vec4 alphaValue, float contrast, float hue, float saturation, float gamma) {
    float textureAlpha = 1.0;
    vec2 alphaMultiplier = step(textureCoordinateRectangle.xy, tileTextureCoordinates);
    textureAlpha = textureAlpha * alphaMultiplier.x * alphaMultiplier.y;
    alphaMultiplier = step(vec2(0.0, 0.0), textureCoordinateRectangle.zw - tileTextureCoordinates);
    textureAlpha = textureAlpha * alphaMultiplier.x * alphaMultiplier.y;
    vec2 translation = textureCoordinateTranslationAndScale.xy;
    vec2 scale = textureCoordinateTranslationAndScale.zw;
    vec2 textureCoordinates = tileTextureCoordinates * scale + translation;
    
    //再投影
    
    if(oneOverMercatorHeight! = 0.0) {
        float latitude = mix(south, north, textureCoordinates.y);
        float sinLatitude = sin(latitude);
        float mercatorY = 0.5 * log((1.0 + sinLatitude) / (1.0 - sinLatitude));
        float mercatorFraction = (mercatorY - southMercatorY) * oneOverMercatorHeight;
        textureCoordinates.y = mercatorFraction;
        if( isReProjection == 0.0) {
            textureCoordinates.y = (tileTextureCoordinates * scale + translation).y;
        }

    }
    vec4 value = texture2D(sampler_texture, textureCoordinates);
    if(addEffect == 1.0) {
        value = depthColor(value);
    }
    value.rgb *= eColor.rgb;
    //           if(eColor.a == 1.0){
    
    //                 value *= eColor;
    //               }
    //               else{
    //                 //value.rgb = (value.rgb + eColor.rgb * eColor.a)/(1.0 + eColor.a);
    //                  value.rgb = value.rgb * (1.0-eColor.a) + eColor.rgb * eColor.a;
    //               }
    value.rgb = (value.rgb + addColor.rgb * addColor.a)/(1.0 + addColor.a);
    vec3 color = value.rgb;
    float alpha = value.a;
    //
    
    color = mix(vec3(0.0, 0.0, 0.0), color, brightness);
    //contrast
    
    color = czm_contrast(color, contrast);
    //hue
    
    color = czm_hue(color, hue);
    // saturation
    
    color = czm_saturation(color, saturation);
    // gamma
    
    color = pow(color, vec3(gamma));
    float sourceAlpha = alpha * textureAlpha;
    float outAlpha = mix(previousColor.a, 1.0, sourceAlpha);
    vec3 outColor = mix(previousColor.rgb * previousColor.a, color, sourceAlpha) / outAlpha;
    return vec4(outColor, outAlpha);
}
//czm_ellipsoid czm_getWgs84EllipsoidEC()
//{
//    vec3 radii = vec3(6378137.0, 6378137.0, 6356752.314245);
//    vec3 inverseRadii = vec3(1.0 / radii.x, 1.0 / radii.y, 1.0 / radii.z);
//    vec3 inverseRadiiSquared = inverseRadii * inverseRadii;
//    czm_ellipsoid temp = czm_ellipsoid(viewMatrix[3].xyz, radii, inverseRadii, inverseRadiiSquared);
//    return temp;
//}
float czm_fade(float cameraDist, float fadeInDist, float fadeOutDist) {
    float fade = clamp((cameraDist - fadeOutDist) / (fadeInDist - fadeOutDist), 0.0, 1.0);
    return fade;
}
vec3 czm_fog(float distanceToCamera, vec3 color, vec3 fogColor) {
    float scalar = distanceToCamera * czm_fogDensity;
    float fog = 1.0 - exp(-(scalar * scalar));
    return mix(color, fogColor, fog);
}
vec3 czm_fog(float distanceToCamera, vec3 color, vec3 fogColor, float fogModifierConstant) {
    float scalar = distanceToCamera * czm_fogDensity;
    float fog = 1.0 - exp(-((fogModifierConstant * scalar + fogModifierConstant) * (scalar * (1.0 + fogModifierConstant))));
    return mix(color, fogColor, fog);
}
vec4 czm_FilterColor (vec4 finalColor) {
    vec4 finalColor1 = vec4(0);
    if(grayFilterEnable) {
        float gray = clamp( dot( finalColor.rgb, vec3(0.333, 0.333, 0.333) ), 0.0, 1.0 );
        finalColor1.rgb = texture2D( colorMapping, vec2( gray, 0.5 ) ).rgb;
        finalColor1.a = finalColor.a;
    }
    else {
        finalColor1 = finalColor;
    }
    return finalColor1;
}
float czm_getLambertDiffuse(vec3 lightDirectionEC, vec3 normalEC) {
    return max(dot(lightDirectionEC, normalEC), 0.0);
}
varying float dotValue;
varying vec3 sunDirectionEC;
varying vec3 normalEC;
void main(	) {
    #if defined( USE_LOGDEPTHBUF ) && defined( USE_LOGDEPTHBUF_EXT )
        
        // Doing a strict comparison with == 1.0 can cause noise artifacts
        // on some platforms. See issue #17623.
        gl_FragDepthEXT = vIsPerspective == 0.0 ? gl_FragCoord.z : log2( vFragDepth ) * logDepthBufFC * 0.5;
    #endif
    
    //vec2 texCoords = vec2( gl_TexCoord[0] );
    vec2 webglUv = texCoords;
    //        webglUv.y = 1.0 - webglUv.y;
    
    webglUv = clamp(webglUv, 0.0, 1.0);
    vec4 lastColor = sampleAndBlend(isAddEffect0, earthColor0, earthAddColor0, u_initialColor, TexSampler0, webglUv, textureRectangle0, textureTransAndScale0, alphaIndex0, brightness0, south1, north1, southMercatorY1, oneOverMercatorHeight1, isReProjection, alphaValue, contrast, hue, saturation, textureGamma);
    lastColor = sampleAndBlend(isAddEffect1, earthColor1, earthAddColor1, lastColor, TexSampler1, webglUv, textureRectangle1, textureTransAndScale1, alphaIndex1, brightness1, south2, north2, southMercatorY2, oneOverMercatorHeight2, isReProjection, alphaValue, contrast, hue, saturation, textureGamma);
    //added fade by zhgu to caculate fog
    
    //    	float cameraDist = length(viewMatrix[3]);
    float cameraDist = length(cameraPosition);
    float fade = czm_fade(cameraDist, fadeInDist, fadeOutDist);
    
    //added lambertDiffuse TODO is it effective? 这个很一般，先忽略吧，毕竟咱们性能不太好啊
    
    //float diffuseIntensity = clamp(czm_getLambertDiffuse(czm_sunDirectionEC, normalEC) * 5.0 + 0.3, 0.0, 1.0);
    //diffuseIntensity = mix(1.0, diffuseIntensity, fade);
    //vec4 finalColor = vec4(color.rgb * diffuseIntensity, color.a);
    vec4 finalColor = lastColor;
    //added fogColor and hdr
    
    // AtmosphereColor atmosFogColor = computeGroundAtmosphereFromSpace(PositionWS, false);
    vec3 c0 = v_fogMieColor;
    vec3 c1 = v_fogRayleighColor;
    vec3 fogColor1 = c0 + finalColor.rgb * c1;
    //we should use hdr
    
    const float fExposure = 2.0;
    fogColor1 = vec3(1.0) - exp(-fExposure * fogColor1);
    
    //fog added
    
    //const float modifier = 0.15;
    //finalColor = vec4(czm_fog(length(ModelPostion), finalColor.rgb, fogColor), finalColor.a);
    finalColor = vec4(czm_fog(v_distance, finalColor.rgb, fogColor1), finalColor.a);
    
    // ---------------------------------------------------------------------------
    
    //ground
    //SUN 这个sun的计算处理了下，我们不能和cesium用一样的参数，这样可能无法模拟真实太阳的位置
    // changed by ztf 此处太阳光照计算废弃
    // vec3 groundAtmosphereColor = vec3(0.0);
    // if(night == 1.0){
    //         AtmosphereColor atmosColor = computeGroundAtmosphereFromSpace(PositionWS, true);
    //         groundAtmosphereColor = atmosColor.mie + finalColor.rgb * atmosColor.rayleigh;
    //         groundAtmosphereColor = vec3(1.0) - exp(-fExposure * groundAtmosphereColor);
    //         //TODO 这个可能要弱一点才行
    //         float sunlitAtmosphereIntensity = clamp((cameraDist - nightfadeOut) / (nightfadeIn - nightfadeOut), 0.0, 1.0);//caculate sun
    //         // used hdr to make HDR look better
    //         sunlitAtmosphereIntensity = max(sunlitAtmosphereIntensity * sunlitAtmosphereIntensity, 0.03);
    //         //mix sun
    //         groundAtmosphereColor = mix(groundAtmosphereColor, fogColor1, sunlitAtmosphereIntensity);
    // }
    // else{
    //         groundAtmosphereColor = fogColor1;
    // }
    vec3 groundAtmosphereColor = fogColor1;
    // ---------------------------------------------------------------------------
    
    
    //use saturation to look better
    groundAtmosphereColor = czm_saturation(groundAtmosphereColor, 1.6);
    //mix
    
    finalColor = vec4(mix(finalColor.rgb, groundAtmosphereColor, fade), finalColor.a);
    finalColor.rgb *= vec3(earthColor0.a);
    //finally you get the color
    
    finalColor = czm_FilterColor(finalColor);
    gl_FragColor = finalColor;
    //now we get the shadow
    
    //          gl_FragColor.rgb = mix(gl_FragColor.rgb, vec3(0.0), (1.0-getShadowMask()));
    vec4 shadow = vec4(vec3(0.0), shadowOpacity * ( 1.0 - getShadowMask() ) );
    gl_FragColor.rgb = mix(gl_FragColor.rgb, shadow.rgb, shadow.a);
    
    // 昼夜和线性颜色叠加 互斥 开启
    
    if(night == 1.0) {
        float diffuseIntensity = czm_getLambertDiffuse(sunDirectionEC, normalize(normalEC)) * 0.9 + 0.2;
        gl_FragColor = vec4(gl_FragColor.rgb * diffuseIntensity, gl_FragColor.a);
    }
    else {
        // // 是否开启颜色叠加 0 关闭 1 开启
        // uniform float gradientColorOverlayEnable;
        // // 颜色叠加方向
        // uniform vec3 mapDirection;
        // // 叠加使用的渐变纹理
        // uniform sampler2D gradientColorMap;
        
        if(gradientColorOverlayEnable == 1.0) {
            float diffuseIntensity = dot(mapDirection, normalize(normalEC));
            float uv_U = (diffuseIntensity + 1.0) / 2.0;// -1 ——> 1 映射到 0 —— 1
            
            float uv_V = 0.1;
            vec4 gradientColor = texture2D(gradientColorMap, vec2(uv_U, uv_V));
            float tempR = gradientColor.r + (1.0 - gradientColor.r) * (1.0 - gradientOpacity);
            float tempG = gradientColor.g + (1.0 - gradientColor.g) * (1.0 - gradientOpacity);
            float tempB = gradientColor.b + (1.0 - gradientColor.b) * (1.0 - gradientOpacity);
            gl_FragColor = vec4(gl_FragColor.rgb * vec3(tempR, tempG, tempB), gl_FragColor.a);
        }

    }
    #ifdef USE_FOG
        
        #ifdef FOG_EXP2
            
            float fogFactor = 1.0 - exp( - fogDensity * fogDensity * fogDepth * fogDepth );
        #else
            
            float fogFactor = smoothstep( fogNear, fogFar, fogDepth );
        #endif
        // @THREE-Modification
        fogFactor = fogFactor >= fogAlpha ? fogAlpha : fogFactor;
        gl_FragColor.rgb = mix( gl_FragColor.rgb, fogColor, fogFactor );
    #endif
}

```