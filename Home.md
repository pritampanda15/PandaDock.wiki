# Welcome to PandaDock Wiki

> **Note**: For comprehensive documentation, please visit **[PandaDock Read the Docs](https://pandadock.readthedocs.io/)**

This wiki provides quick-access guides and community resources for PandaDock users.

---

## 📚 Documentation

- **[Read the Docs](https://pandadock.readthedocs.io/)** - Complete API documentation, tutorials, and guides
- **[Main README](https://github.com/pritampanda15/PandaDock#readme)** - Overview, installation, and quick start
- **[Benchmarking Guide](https://github.com/pritampanda15/PandaDock/tree/main/benchmarking)** - Reproduce benchmark results

---

## 🚀 Quick Links

### Getting Started
- [Installation Guide](https://pandadock.readthedocs.io/en/latest/getting_started/installation.html)
- [Quick Start Tutorial](https://pandadock.readthedocs.io/en/latest/getting_started/quickstart.html)
- [Algorithm Selection Guide](https://pandadock.readthedocs.io/en/latest/algorithms/selection_guide.html)

### Common Tasks
- [Basic Docking](https://github.com/pritampanda15/PandaDock#basic-molecular-docking)
- [GPU-Accelerated Docking](https://github.com/pritampanda15/PandaDock#gpu-accelerated-docking)
- [Flexible Docking](https://github.com/pritampanda15/PandaDock#flexible-induced-fit-docking)
- [Metal Coordination](https://github.com/pritampanda15/PandaDock#metal-coordinating-ligands)

---

## 📊 Performance Highlights

**Benchmarked on 150 diverse protein-ligand complexes (PDBbind v2020)**

| Algorithm | Success Rate | RMSD < 2Å | Mean RMSD | Runtime |
|-----------|--------------|-----------|-----------|---------|
| enhanced_hierarchical_cpu | 100% | 99.3% | 0.014 Å | 0.30s |
| enhanced_hierarchical_gpu | 91.3% | 99.3% | 0.015 Å | 0.82s |
| cuda_genetic_algorithm | 100% | 99.3% | 0.014 Å | 35.24s |

[See Full Benchmark Results →](https://github.com/pritampanda15/PandaDock#benchmark-performance)

---

## ❓ Community Resources

- **[[FAQ]]** - Frequently asked questions
- **[[Troubleshooting]]** - Common issues and solutions
- **[[Examples]]** - Real-world usage examples
- **[[Performance Tips]]** - Optimize your docking runs

---

## 🐛 Getting Help

- **Issues**: [GitHub Issues](https://github.com/pritampanda15/PandaDock/issues)
- **Discussions**: [GitHub Discussions](https://github.com/pritampanda15/PandaDock/discussions)
- **Documentation**: [Read the Docs](https://pandadock.readthedocs.io/)

---

## 📖 Additional Resources

### For Researchers
- [Benchmarking Suite](https://github.com/pritampanda15/PandaDock/tree/main/benchmarking) - Reproduce published results
- [Citation Information](https://github.com/pritampanda15/PandaDock#citation)

### For Developers
- [Contributing Guide](https://github.com/pritampanda15/PandaDock/blob/main/CONTRIBUTING.md)
- [API Documentation](https://pandadock.readthedocs.io/en/latest/api/)

---

**Last Updated**: December 2025 | **Version**: 3.0.0
