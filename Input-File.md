The input file controls all operations performed by HiFiLES.  Below is a (hopefully) comprehensive list of all inputs available for use in the code.

***

### Solver Parameters

* equation
 + 0 | Solve the full Euler/Navier-Stokes equations [default]
 + 1 | Solve the scalar advection/diffusion equation
* viscous
 + 0 | Inviscid [Euler equations] (0) [default]
 + 1 | Viscous [Navier-Stokes equations] (1)
* riemann_solve_type: Inviscid Riemann solver to use at all element interface flux points
 + 0 | Scalar diffusion [Rusanov] [default]
 + 1 | Lax-Friedrich [for advection/diffusion only]
 + 2 | Roe
* ic_form: Initial condition type
 + 0 | Isentropic vortex test case
 + 1 | Uniform flow [default]
 + 2 | Sine wave
* test_case: Are we running a case with an analytical solution?  If so, which one? 
 + 0 | No test case [default]
 + 1 | Isentropic Vortex
 + 2 | Advection-Equation [?]
* order: Order of basis polynomials
* dt_type: Which type of time-advancement
 + 0 | Constant, user-supplied step size [default]
 + 1 | Global minimum CFL-based time step
 + 2 | Local CFL-based time stepping
* dt: Time step in non-dimensional units
* n_steps: Number of time steps (iterations) to perform
* adv_type: Time integration method
 + 0 | Forward Euler
 + 3 | Low-Storage 4th-order 5-stage Runge-Kutta
* tau: "tau" factor used in LDG flux
 + 0 by default
* pen_fact: Penalty factor for LDG flux
 + 0.5 by default

### Restart Options
* restart_flag: Start from a restart file or no?
 + 0 | No [default]
 + 1 | Yes
* restart_iter: Iteration number to restart from (must match number in restart file name)
* n_restart_files: Number of restart files make up the case we are restarting (corresponds to the number of processors used when the restart file was made)

### Mesh Options
* mesh_file: Name of the mesh file to use
* dx_cyclic: Length (in x-direction) of periodic domain
 + Infinity by default [not a periodic domain]
* dy_cyclic: Length (in y-direction) of periodic domain
 + Infinity by default [not a periodic domain]
* dz_cyclic: Length (in z-direction) of periodic domain
 + Infinity by default [not a periodic domain]

### Data Output Options
* p_res: Plotting resolution, number of "plot points" per direction in each cell
* write_type: File type for solution data output
 + 0 | Paraview .vtu (VTK Unstructured) type (0) [default]
 + 1 | Tecplot

n_diagnostic_fields
0
inters_cub_order                  // Order of cubature rule for integrating over element interfaces
3
volume_cub_order                  // Order of cubature rule for integrating over element volumes
3
plot_freq
10
restart_dump_freq
10000
monitor_integrals_freq
0
monitor_res_freq
10
monitor_cp_freq                   // specify output frequency of file containing cp point values on surface. 0: no output.
100
res_norm_type                     // 0:infinity norm, 1:L1 norm, 2:L2 norm
2
error_norm_type                   // 0:infinity norm, 1:L1 norm, 2:L2 norm
2
res_norm_field                    // Density
0
---------------------------
Wave Equation parameters
---------------------------
wave_speed_x
1.
wave_speed_y
0.
wave_speed_z
0.
lambda                            // 1: upwind
1
---------------------------
Element parameters
---------------------------
upts_type_tri
0
fpts_type_tri
0
vcjh_scheme_tri
1
c_tri
0.0
sparse_tri
0
upts_type_quad
0
vcjh_scheme_quad
0
eta_quad
0.0
sparse_quad
0
upts_type_hexa
0
vcjh_scheme_hexa
0
eta_hexa
0.
sparse_hexa
0
upts_type_tet
1
fpts_type_tet
0
vcjh_scheme_tet
0
eta_tet
0.0
sparse_tet
0
upts_type_pri_tri
0
upts_type_pri_1d
0
vcjh_scheme_pri_1d
0
eta_pri
0.0
sparse_pri
0
------------------------------------
Fluid Parameters
------------------------------------
gamma
1.4
prandtl 
0.72
S_gas
120.
T_gas
291.15
R_gas
286.9
mu_gas
1.827E-05
-----------------------------------
Boundary conditions
-----------------------------------
---------
Viscous
---------
fix_vis                               // 0: Sutherland's law, 1: Constant viscosity
0.
Mach_free_stream 
0.2
nx_free_stream 
1.
ny_free_stream 
0.
nz_free_stream
0.
Re_free_stream 
20.
L_free_stream 
1.
T_free_stream 
300 
Mach_wall 
0.0
nx_wall
1.
ny_wall
0.
nz_wall 
0.
T_wall    
300
Mach_c_ic
0.2
nx_c_ic
1.
ny_c_ic 
0.
nz_c_ic
0.
Re_c_ic
20
T_c_ic
300
-----------
Inviscid
-----------
rho_c_ic
1.0
u_c_ic
1.0
v_c_ic
0.0
w_c_ic
0.0
p_c_ic
17.857142857142854098
rho_bound 
1.
u_bound  
1.0
v_bound 
0.0
w_bound 
0.0
p_bound 
17.857142857142854098
----------------------------------
Mesh Deformation Options
----------------------------------
// 0: Static Mesh, 1: Linear-Elastic Deformation, 2: Rigid Movement, 3: Sin/Cos Perturbations (Test Case), 4: Blending Functions
motion_flag
1
GCL_flag                          // 0: No GCL  1: Solve GCL
0
n_deform_iters                    // number of steps to perform during each deform process
1
mesh_output_freq                  // Frequency to output mesh to file (-1: use plot_freq)
9999999
mesh_output_format                 // 0: Gambit, 1: Gmsh (but, Gambit not working yet)
1
blend_dist
3
// moving_boundaries: Control motion for linear-elastic deformation
// <n_moving_bnds>
//   <bnd name 1> <motion type 1> <motion params 1>
//   <bnd name 2> <motion type 2> <motion params 2>
// boundary name: name (in mesh file) of moving boundary
// motion type:                motion params:
//   0: constant velocity        [vx,vy,vz] 
//   1: oscillatory motion       [Ax,Ay,Az,Atheta,Wx,Wy,Wz,Wtheta]
//                               (x = Ax*sin(2*pi*Wx*t), y = ...)
moving_boundaries
1
Slip_Wall  1    -2 2 0 0  2 2 0 0

*work in progress*
