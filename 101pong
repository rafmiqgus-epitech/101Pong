#!/usr/bin/env python3

import math
import sys

HELP_TEXT = """USAGE
    ./101pong.py x0 y0 z0 x1 y1 z1 n

DESCRIPTION
    x0 	 ball abscissa at t - 1
    y0 	 ball ordinate at t - 1
    z0 	 ball height at t - 1
    x1 	 ball abscissa at t 
    y1 	 ball ordinate at t 
    z1 	 ball height at t 
    n  	 time shift (greater than or equal to zero, integer)"""

USAGE_ERROR = "Usage: python3 101pong.py x0 y0 z0 x1 y1 z1 n\n"
VALUE_ERROR = "Error: All arguments must be numbers\n"


def parse_args(argv):
    if len(argv) > 1 and argv[1] == "-h":
        print(HELP_TEXT)
        sys.exit(0)

    if len(argv) != 8:
        sys.stderr.write(USAGE_ERROR)
        sys.exit(84)

    try:
        x0, y0, z0 = map(float, argv[1:4])
        x1, y1, z1 = map(float, argv[4:7])
        n = int(argv[7])
    except ValueError:
        sys.stderr.write(VALUE_ERROR)
        sys.exit(84)

    return (x0, y0, z0), (x1, y1, z1), n


def velocity_vector(previous, current):
    return tuple(curr - prev for prev, curr in zip(previous, current))


def future_position(current, velocity, time_shift):
    return tuple(coord + component * time_shift for coord, component in zip(current, velocity))


def time_until_paddle(z_position, vz):
    if vz == 0:
        return None
    return -z_position / vz


def print_future(position, time_shift):
    x, y, z = position
    print(f"At time t + {time_shift}, ball coordinates will be:\n({x:.2f}, {y:.2f}, {z:.2f})")


def main():
    previous, current, n = parse_args(sys.argv)
    vx, vy, vz = velocity_vector(previous, current)

    speed = math.sqrt(vx**2 + vy**2 + vz**2)
    print(f"The velocity vector of the ball is:\n({vx:.2f}, {vy:.2f}, {vz:.2f})")

    future_coords = future_position(current, (vx, vy, vz), n)
    t_hit = time_until_paddle(current[2], vz)

    if t_hit is None or t_hit < 0:
        print_future(future_coords, n)
        print("The ball won't reach the paddle.")
        return

    angle = math.degrees(math.asin(abs(vz) / speed))
    print_future(future_coords, n)
    print(f"The incidence angle is:\n{angle:.2f} degrees")


if __name__ == "__main__":
    main()
