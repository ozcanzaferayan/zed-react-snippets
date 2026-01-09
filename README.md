# ES7+ React/Redux/React-Native snippets for Zed

JavaScript and TypeScript code snippets for React, Redux, React-Native and GraphQL in ES7+ with Babel plugin features.

This is a port of the popular VSCode extension [ES7+ React/Redux/React-Native snippets](https://github.com/r5n-labs/vscode-react-javascript-snippets) for the Zed editor.

## Installation

### Method 1: Install from Zed Extensions (Recommended)

1. Open Zed editor
2. Press `Cmd+Shift+P` (macOS) or `Ctrl+Shift+P` (Linux/Windows)
3. Type "zed: extensions"
4. Search for "ES7+ React"
5. Click Install

### Method 2: Install as Dev Extension

1. Clone this repository:
   ```bash
   git clone https://github.com/ozcanzaferayan/zed-react-snippets.git
   ```

2. Open Zed editor
3. Press `Cmd+Shift+P` (macOS) or `Ctrl+Shift+P` (Linux/Windows)
4. Type "zed: install dev extension"
5. Select the `es7-react-snippets` folder from where you cloned it
6. Restart Zed

## Supported languages

- JavaScript (.js)
- TypeScript (.ts)
- JavaScript React (.jsx)
- TypeScript React (.tsx)

## Snippets

### TypeScript React

| Prefix | Description |
| --- | --- |
| `tsrcc` | TypeScript React Class Component |
| `tsrce` | TypeScript React Class Export Component |
| `tsrfce` | TypeScript React Functional Export Component |
| `tsrfc` | TypeScript React Functional Component |
| `tsrafce` | TypeScript React Arrow Function Export Component |
| `tsrafc` | TypeScript React Arrow Function Component |
| `tsrpc` | TypeScript React Pure Component |
| `tsrpce` | TypeScript React Pure Component Export |
| `tsrcredux` | TypeScript React Class Component with Redux |
| `tsrnf` | TypeScript React Native Function Component |
| `tsrnfs` | TypeScript React Native Function Component with Styles |

### React

| Prefix | Description |
| --- | --- |
| `rafc` | React Arrow Function Component |
| `rafcp` | React Arrow Function Component with PropTypes |
| `rafce` | React Arrow Function Export Component |
| `rcc` | React Class Component |
| `rccp` | React Class Component with PropTypes |
| `rcredux` | React Class Component with Redux |
| `rcreduxp` | React Class Component with Redux and PropTypes |
| `rce` | React Class Export Component |
| `rcep` | React Class Export Component with PropTypes |
| `rpce` | React Pure Class Export Component |
| `rpc` | React Pure Component |
| `rpcp` | React Pure Component with PropTypes |
| `rmc` | React Memo Function Component |
| `rmcp` | React Memo Function Component with PropTypes |
| `rfc` | React Functional Component |
| `rfcredux` | React Functional Component with Redux |
| `rfcreduxp` | React Functional Component with Redux and PropTypes |
| `rfcp` | React Functional Component with PropTypes |
| `rfce` | React Functional Export Component |

### React Native

| Prefix | Description |
| --- | --- |
| `rnc` | React Native Component |
| `rnce` | React Native Component Export |
| `rncs` | React Native Component with Styles |
| `rnf` | React Native Functional Component |
| `rnfs` | React Native Functional Component with Styles |
| `rnfe` | React Native Functional Export Component |
| `rnfes` | React Native Functional Export Component with Styles |
| `rnpc` | React Native Pure Component |
| `rnpce` | React Native Pure Component Export |

### React Hooks

| Prefix | Description |
| --- | --- |
| `useStateSnippet` | useState Hook |
| `useEffectSnippet` | useEffect Hook |
| `useContextSnippet` | useContext Hook |
| `useReducerSnippet` | useReducer Hook |
| `useCallbackSnippet` | useCallback Hook |
| `useMemoSnippet` | useMemo Hook |
| `useRefSnippet` | useRef Hook |
| `useImperativeHandleSnippet` | useImperativeHandle Hook |
| `useLayoutEffectSnippet` | useLayoutEffect Hook |

### Redux

| Prefix | Description |
| --- | --- |
| `redux` | Import Redux connect |
| `rxaction` | Redux Action |
| `rxconst` | Redux Constant |
| `rxreducer` | Redux Reducer |
| `rxselect` | Redux Selector |
| `rxslice` | Redux Slice |
| `reduxmap` | Redux mapStateToProps and mapDispatchToProps |

### Import

| Prefix | Description |
| --- | --- |
| `imp` | Import |
| `imn` | Import no module name |
| `imd` | Import destructing |
| `ime` | Import everything |
| `ima` | Import as |
| `imr` | Import React |
| `imrc` | Import React and Component |
| `imrcp` | Import React, Component and PropTypes |
| `imrm` | Import React and memo |
| `imrmp` | Import React, memo and PropTypes |
| `imrpc` | Import React and PureComponent |
| `imrpcp` | Import React, PureComponent and PropTypes |
| `imrd` | Import ReactDOM |
| `impt` | Import PropTypes |
| `imrr` | Import BrowserRouter, Route, NavLink |
| `imbr` | Import BrowserRouter |
| `imbrc` | Import Route, Switch, NavLink, Link |
| `imbrs` | Import Switch |
| `imbrl` | Import Link |
| `imbrnl` | Import NavLink |
| `imrn` | Import React-Native Component |

### Export

| Prefix | Description |
| --- | --- |
| `exp` | Export default |
| `exd` | Export destructing |
| `exa` | Export as |
| `enf` | Export named function |
| `edf` | Export default function |
| `ednf` | Export default named function |
| `exptp` | Export type |
| `expint` | Export interface |

### PropTypes

| Prefix | Description |
| --- | --- |
| `pta` | PropTypes array |
| `ptar` | PropTypes array required |
| `ptb` | PropTypes bool |
| `ptbr` | PropTypes bool required |
| `ptf` | PropTypes func |
| `ptfr` | PropTypes func required |
| `ptn` | PropTypes number |
| `ptnr` | PropTypes number required |
| `pto` | PropTypes object |
| `ptor` | PropTypes object required |
| `pts` | PropTypes string |
| `ptsr` | PropTypes string required |
| `ptnd` | PropTypes node |
| `ptndr` | PropTypes node required |
| `ptel` | PropTypes element |
| `ptelr` | PropTypes element required |
| `pti` | PropTypes instanceOf |
| `ptir` | PropTypes instanceOf required |
| `pte` | PropTypes oneOf |
| `pter` | PropTypes oneOf required |
| `ptet` | PropTypes oneOfType |
| `ptetr` | PropTypes oneOfType required |
| `ptao` | PropTypes arrayOf |
| `ptaor` | PropTypes arrayOf required |
| `ptoo` | PropTypes objectOf |
| `ptoor` | PropTypes objectOf required |
| `ptsh` | PropTypes shape |
| `ptshr` | PropTypes shape required |
| `ptex` | PropTypes exact |
| `ptexr` | PropTypes exact required |
| `ptany` | PropTypes any |

### Console

| Prefix | Description |
| --- | --- |
| `clg` | console.log |
| `clo` | console.log object |
| `clj` | console.log JSON.stringify |
| `cas` | console.assert |
| `ccl` | console.clear |
| `cco` | console.count |
| `cdi` | console.dir |
| `cer` | console.error |
| `cgr` | console.group |
| `cge` | console.groupEnd |
| `ctr` | console.trace |
| `ctm` | console.time |
| `cte` | console.timeEnd |
| `cwa` | console.warn |
| `cin` | console.info |
| `ctl` | console.table |

### React Lifecycle Methods

| Prefix | Description |
| --- | --- |
| `rconst` | Class constructor |
| `est` | Empty state |
| `cdm` | componentDidMount |
| `scu` | shouldComponentUpdate |
| `cdup` | componentDidUpdate |
| `cwun` | componentWillUnmount |
| `gdsfp` | getDerivedStateFromProps |
| `gsbu` | getSnapshotBeforeUpdate |
| `sst` | setState object |
| `ssf` | setState function |
| `props` | this.props |
| `state` | this.state |
| `bnd` | bind this |
| `cp` | destructure props |
| `cs` | destructure state |
| `cref` | createRef |
| `rcontext` | React.createContext |

### Testing

| Prefix | Description |
| --- | --- |
| `desc` | describe block |
| `test` | test block |
| `testa` | test async block |
| `tit` | it block |
| `tita` | it async block |
| `stest` | React test setup |
| `srtest` | React test setup with Redux |
| `sntest` | React Native test setup |
| `snrtest` | React Native test setup with Redux |

### Others

| Prefix | Description |
| --- | --- |
| `hoc` | Higher-Order Component |
| `hocredux` | Higher-Order Component with Redux |
| `met` | Method |
| `pge` | Property get |
| `pse` | Property set |
| `fre` | forEach |
| `fof` | for...of |
| `fin` | for...in |
| `anfn` | Anonymous function |
| `nfn` | Named function |
| `dob` | Destructing object |
| `dar` | Destructing array |
| `sti` | setInterval |
| `sto` | setTimeout |
| `prom` | Promise |
| `cmmb` | Comment big block |
| `tpf` | typeof |
| `rnstyle` | React Native StyleSheet |

## Author

**Zafer AYAN**
- Email: ozcanzaferayan@gmail.com
- GitHub: [@zaferayan](https://github.com/ozcanzaferayan)

## Credits

This extension is inspired by and ported from the original VSCode extension created by [dsznajder](https://github.com/dsznajder).

Original repository: [vscode-react-javascript-snippets](https://github.com/r5n-labs/vscode-react-javascript-snippets)

## License

MIT - See [LICENSE](LICENSE) file for details

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

If you encounter any issues or have suggestions, please file an issue on the [GitHub repository](https://github.com/ozcanzaferayan/zed-react-snippets/issues).
