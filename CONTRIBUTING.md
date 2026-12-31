# Contributing

Thank you for contributing to Android Kernel Backports.

## Supported Kernels
- Linux 4.4
- Linux 4.9
- Linux 4.19

## Patch Requirements

Every patch must include:

- Original upstream commit SHA, if applicable.
- Original upstream commit URL.
- Target kernel version.
- Subsystem.
- Explanation of the changes.
- Dependencies.
- Testing results.

## Quality Standards

- Keep patches independently applicable where possible.
- Avoid unrelated modifications.
- Preserve Android-specific functionality.
- Never claim hardware compatibility without testing.
- Document conflicts and required adaptations.

## Testing

Every patch must disclose its testing status.

Allowed statuses:
- NOT TESTED
- BUILD TESTED
- QEMU TESTED
- DEVICE TESTED
