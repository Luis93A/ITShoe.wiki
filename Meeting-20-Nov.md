**New data analysis:**

-> Raw data normalize [-1; 1]

-> F_n=((F_n/1024)*2)-1;

-> Zero definition (Force cap increase 1,5N to 3N)

**New Input:**

Fh_x = -F5x0.7071 +F6x0.7071 -F7x0.7071 +F8x0.7071;
**&**
Fh_y =  F5x0.7071 +F6x0.7071 -F7x0.7071 -F8x0.7071;

Input(200,nsteps);

Targets(4,nsteps);



